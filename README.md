// rpg_esp32.ino  -  turn-based RPG for ESP32 + SSD1306 OLED (128x64, I2C) + 6 push buttons
//
// Libraries (Arduino IDE > Library Manager):
//   - "Adafruit SSD1306"
//   - "Adafruit GFX Library"
// Board: any ESP32 dev board (e.g. "ESP32 Dev Module")
//
// WIRING
//   OLED  : VCC -> 3V3, GND -> GND, SDA -> GPIO 21, SCL -> GPIO 22
//   Buttons: one leg to the GPIO below, the other leg to GND
//            (the internal pull-up is used, so NO external resistor is needed)
//     A     -> GPIO 25
//     B     -> GPIO 33
//     RIGHT -> GPIO 26
//     LEFT  -> GPIO 27
//     UP    -> GPIO 13
//     DOWN  -> GPIO 14


#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>


// =====================================================================
//  CONFIG (128x64 px / 6x8 px per character)
// =====================================================================
const int COLS = 21;
const int ROWS = 8;
const unsigned long FRAME_MS = 33;


#define SCREEN_WIDTH   128
#define SCREEN_HEIGHT  64
#define OLED_ADDR      0x3C     // some modules use 0x3D
#define OLED_RESET     -1       // no reset pin
const int PIN_SDA = 21;
const int PIN_SCL = 22;


enum Btn { B_A, B_B, B_RIGHT, B_LEFT, B_UP, B_DOWN, B_COUNT };
// Same order as the enum above
const int BTN_PINS[B_COUNT] = { 25, 33, 26, 27, 13, 14 };
const unsigned long DEBOUNCE_MS = 25;

// =====================================================================
//  TYPES
//  All structs and enums are declared HERE, before any function.
//  The Arduino IDE auto-generates function prototypes and places them
//  before the first function; if a type were defined further down, the
//  compiler would fail with "'Exit' does not name a type".
// =====================================================================
struct Fighter {
  const char* name;
  int hp, maxHp, mp, maxMp, atk, def, potions;
  const char* art[4]; // 4 rows, up to 8 columns
};

enum EnemyId { E_GOBLIN, E_SLIME, E_SPIDER };

struct Exit {
  int x, y;          // tile that triggers the exit
  int toMap;         // map to go to
  int toX, toY;      // where the player appears there
  char sym;          // symbol drawn on the map (0 = default 'D')
  bool needsKey;     // locked until the player has the key
};

struct MapDef {
  const char* name;
  const char* tiles[ROWS];
  int enemyCount;    // roaming enemies spawned when entering
  int enemyType;     // type of roaming enemy
  int exitCount;
  Exit exits[2];
  bool hasNpc;       // is there an NPC on this map?
  int npcX, npcY;    // where the NPC stands
  bool hasBoss;      // is there a boss on this map?
  int bossX, bossY;  // center of the boss (it is 9 tiles wide)
};

enum MapId { MAP_CAVE, MAP_OUTSIDE, MAP_CAVE2, MAP_VILLAGE, MAP_LAIR };

struct Roamer { int x, y; bool alive; int type; };

enum GameState { STATE_MENU, STATE_EXPLORE, STATE_BATTLE, STATE_DIALOGUE };

enum BattleState { BS_CHOOSE, BS_MESSAGE, BS_ENEMY_TURN, BS_WON, BS_LOST, BS_FLED, BS_EXIT };


static inline int imin(int a, int b) { return a < b ? a : b; }
static inline int imax(int a, int b) { return a > b ? a : b; }


// =====================================================================
//  PLATFORM LAYER (ESP32 / OLED / push buttons)
// =====================================================================
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);


static char screenBuf[ROWS][COLS + 1];
static char lastBuf[ROWS][COLS + 1];     // what is currently on the OLED


static bool pressedNow[B_COUNT];         // "just pressed" in this frame
static bool pendingPress[B_COUNT];       // presses caught between frames
static bool rawLast[B_COUNT];            // last raw reading
static bool stable[B_COUNT];             // debounced state (true = held down)
static unsigned long lastChange[B_COUNT];


void platformInit() {
  Serial.begin(115200);


  for (int i = 0; i < B_COUNT; i++) {
    pinMode(BTN_PINS[i], INPUT_PULLUP);
    rawLast[i] = false;
    stable[i] = false;
    lastChange[i] = 0;
    pendingPress[i] = false;
    pressedNow[i] = false;
  }


  Wire.begin(PIN_SDA, PIN_SCL);
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR, true, false)) {
    Serial.println("OLED not found - check wiring and I2C address");
    for (;;) delay(1000);
  }
  Wire.setClock(400000);               // fast I2C: redraws take ~25 ms


  display.setTextSize(1);              // 6x8 px per character -> 21 x 8 grid
  display.setTextColor(SSD1306_WHITE);
  display.setTextWrap(false);
  display.clearDisplay();
  display.display();


  memset(lastBuf, 0, sizeof(lastBuf)); // forces the first frame to be drawn
}


// Called on EVERY pass of loop(), so short taps are never missed.
// Buttons are active LOW (pressed = connected to GND).
void pollButtons() {
  unsigned long now = millis();
  for (int i = 0; i < B_COUNT; i++) {
    bool raw = (digitalRead(BTN_PINS[i]) == LOW);
    if (raw != rawLast[i]) {           // reading changed: restart the debounce timer
      rawLast[i] = raw;
      lastChange[i] = now;
    }
    if (raw != stable[i] && (now - lastChange[i]) >= DEBOUNCE_MS) {
      stable[i] = raw;                 // reading stayed the same long enough
      if (raw) pendingPress[i] = true; // register one press per push
    }
  }
}


// Fills pressedNow[] with the buttons pressed since last frame ("just pressed")
void updateInput() {
  for (int i = 0; i < B_COUNT; i++) {
    pressedNow[i] = pendingPress[i];
    pendingPress[i] = false;
  }
}


bool justPressed(Btn b) { return pressedNow[b]; }
bool anyJustPressed() {
  for (int i = 0; i < B_COUNT; i++) if (pressedNow[i]) return true;
  return false;
}


int randomInt(int n) { return (int)random(n); }   // 0 .. n-1


// ---- drawing API (the only things the game may use to draw) ----
void gfxClear() {
  for (int r = 0; r < ROWS; r++) {
    memset(screenBuf[r], ' ', COLS);
    screenBuf[r][COLS] = 0;
  }
}


void gfxText(int col, int row, const char* s) {
  if (row < 0 || row >= ROWS) return;
  for (; *s && col < COLS; ++s, ++col)
    if (col >= 0) screenBuf[row][col] = *s;
}


void gfxBar(int col, int row, int w, int cur, int maxv) {
  int fill = maxv > 0 ? (w * cur) / maxv : 0;
  if (cur > 0 && fill == 0) fill = 1;
  for (int i = 0; i < w; i++)
    if (col + i < COLS) screenBuf[row][col + i] = (i < fill) ? '#' : '-';
}


// One map tile = one character cell (6x8 px on the OLED)
void gfxTile(int col, int row, char tile) {
  if (col >= 0 && col < COLS && row >= 0 && row < ROWS) screenBuf[row][col] = tile;
}


// Sends the text grid to the OLED, but only if something changed
void gfxPresent() {
  if (memcmp(screenBuf, lastBuf, sizeof(screenBuf)) == 0) return;
  memcpy(lastBuf, screenBuf, sizeof(screenBuf));


  display.clearDisplay();
  for (int r = 0; r < ROWS; r++) {
    display.setCursor(0, r * 8);
    display.print(screenBuf[r]);
  }
  display.display();
}


// =====================================================================
//  GAME LOGIC  -  identical on PC and ESP32
// =====================================================================


Fighter player;
Fighter enemy;


const Fighter ENEMY_TYPES[] = {
  {"Goblin", 20, 20, 0, 0, 7, 2, 0,
    { " /\\_/\\ ",
      " (o_o) ",
      " /|_|\\ ",
      "  d b  " } },
  {"Slime", 12, 12, 0, 0, 5, 1, 0,
    { "  ___  ",
      " (o o) ",
      " /   \\ ",
      " ~~~~~ " } },
  {"Great Maw", 50, 50, 0, 0, 10, 3, 0,
    { "\\(oOOo)/",
      "/\\_VV_/\\",
      "//|##|\\\\",
      "/ /  \\ \\" } },
};
const int ENEMY_TYPE_COUNT = sizeof(ENEMY_TYPES) / sizeof(ENEMY_TYPES[0]);


void resetPlayer() {
  player = {"Hero", 40, 40, 10, 10, 9, 3, 3};
}


// ---------------------------------------------------------------------
//  MAPS
//  '#' = wall, '.' = floor. Every row must be exactly 21 characters.
// ---------------------------------------------------------------------


const MapDef MAPS[] = {
  { "Cave",
    { "#####################",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#####################" },
    3, E_GOBLIN,                   // goblins(3)
    2, { {18, 6, MAP_OUTSIDE, 4, 6},
         {3, 2, MAP_CAVE2, 2, 2, 'H'} } },


  { "Outside",
    { "TTTTTTTTTTTTTTTTTTTTT",
      "T,,,..........~~~...T",
      "T,,.....T.....~~~...T",
      "T.......TT..........T",
      "T...................T",
      "T...................T",
      "T..........T........T",
      "TTTTTTTTTTTTTTTTTTTTT"  },
    2, E_SLIME,                       // slimes(2)
    2, { {2, 6, MAP_CAVE, 16, 6},
         {19, 4, MAP_VILLAGE, 2, 4, '>'} } },


  { "Cave F2",
    { "#####################",
      "#...................#",
      "#...###.........#...#",
      "#...#...............#",
      "#...................#",
      "#.........###.......#",
      "#.........#.........#",
      "#####################" },
    4, E_GOBLIN,                   // goblins(4)
    2, { {3, 2, MAP_CAVE, 5, 2, 'H'},
         {19, 3, MAP_LAIR, 3, 3, 'L', true} } },   // locked door to the boss


  { "Village",
    { "TTTTTTTTTTTTTTTTTTTTT",
      "T.###.........###...T",
      "T.###.........###...T",
      "T...................T",
      "T...................T",
      "T...................T",
      "T..###.......###....T",
      "TTTTTTTTTTTTTTTTTTTTT" },
    0, E_SLIME,                    // safe area
    1, { {1, 4, MAP_OUTSIDE, 18, 4, '<'} },
    true, 10, 4 },                 // NPC in the center


  { "Spider Lair",
    { "#####################",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#...................#",
      "#####################" },
    0, E_GOBLIN,                   // no roaming enemies
    1, { {1, 3, MAP_CAVE2, 18, 3, '<'} },
    false, 0, 0,                   // no NPC
    true, 14, 3 },                 // boss: occupies columns 10-18 on row 3
};


int currentMap = MAP_CAVE;     // which map the player is in


// ---------- roaming enemies ----------


const int MAX_ROAMERS = 4;
Roamer roamers[MAX_ROAMERS];
int roamerCount = 0;
int battleRoamer = -1;                 // which roamer we are fighting
const int ENEMY_MOVE_FRAMES = 15;      // enemies step every ~0.5 s
int enemyTick = 0;


// Player position (one tile)
int px = 10, py = 4;
bool hasKey = false;                   // cave key from the village NPC
bool bossDefeated = false;             // the Great Maw is dead
bool isBossFight = false;              // current battle is the boss


// ---------- state machines ----------
GameState state = STATE_MENU;


BattleState bstate = BS_CHOOSE;
BattleState afterMessage = BS_CHOOSE;


char msg[64];
int menuIndex = 0;
const char* MENU_LABELS[4] = {"Attack", "Skill", "Item", "Run"};


// ---------- dialogue ----------
const char* dlgSpeaker = "";
const char* dlgPages[4];
int dlgCount = 0;
int dlgPage = 0;


// ---------- map helpers ----------
char tileAt(int x, int y) {
  if (x < 0 || x >= COLS || y < 0 || y >= ROWS) return '#';
  return MAPS[currentMap].tiles[y][x];
}


bool isWall(char t) {
  return t == '#' || t == 'T' || t == '~';
}


bool npcAt(int x, int y) {
  const MapDef& m = MAPS[currentMap];
  return m.hasNpc && m.npcX == x && m.npcY == y;
}


bool nextToNpc() {
  const MapDef& m = MAPS[currentMap];
  return m.hasNpc && abs(m.npcX - px) + abs(m.npcY - py) == 1;
}


// The boss is 9 tiles wide: bossX-4 .. bossX+4 on row bossY
bool bossAt(int x, int y) {
  const MapDef& m = MAPS[currentMap];
  return m.hasBoss && !bossDefeated && y == m.bossY && abs(x - m.bossX) <= 4;
}


// Is the player standing right next to any boss tile?
bool bossAdjacent() {
  return bossAt(px - 1, py) || bossAt(px + 1, py) ||
         bossAt(px, py - 1) || bossAt(px, py + 1);
}


// Returns the exit on this tile, or nullptr
const Exit* exitAt(int x, int y) {
  const MapDef& m = MAPS[currentMap];
  for (int i = 0; i < m.exitCount; i++)
    if (m.exits[i].x == x && m.exits[i].y == y) return &m.exits[i];
  return nullptr;
}


// Walls, the NPC and the boss block movement (for the player and for enemies)
bool canStand(int x, int y) {
  return !isWall(tileAt(x, y)) && !npcAt(x, y) && !bossAt(x, y);
}


// Is another living enemy on this tile? (self is skipped so an enemy doesn't block itself)
bool roamerAt(int x, int y, const Roamer* self) {
  for (int i = 0; i < roamerCount; i++) {
    if (&roamers[i] == self || !roamers[i].alive) continue;
    if (roamers[i].x == x && roamers[i].y == y) return true;
  }
  return false;
}


// Touching the player = same tile or directly next to it (up, down, left, right)
bool touchingPlayer(const Roamer& r) {
  return abs(r.x - px) + abs(r.y - py) <= 1;
}


// Puts a roamer on a random free spot away from the player and other enemies
void placeRoamer(Roamer& r) {
  for (int tries = 0; tries < 200; tries++) {
    int x = 1 + randomInt(COLS - 2);
    int y = 1 + randomInt(ROWS - 2);
    if (!canStand(x, y)) continue;
    if (roamerAt(x, y, &r)) continue;
    if (abs(x - px) + abs(y - py) * 3 < 10) continue;   // not near the player
    r.x = x;
    r.y = y;
    r.alive = true;
    return;
  }
}


void loadMap(int id, int x, int y) {
  currentMap = id;
  px = x;
  py = y;
  enemyTick = 0;
  roamerCount = imin(MAPS[id].enemyCount, MAX_ROAMERS);
  for (int i = 0; i < MAX_ROAMERS; i++) roamers[i].alive = false;
  for (int i = 0; i < roamerCount; i++) {
    roamers[i].type = MAPS[id].enemyType;
    placeRoamer(roamers[i]);
  }
}


void newGame() {
  resetPlayer();
  hasKey = false;
  bossDefeated = false;
  isBossFight = false;
  loadMap(MAP_CAVE, 10, 4);
}


// ---------- dialogue helpers ----------
void startNpcDialogue() {
  dlgSpeaker = "Elder";
  dlgPage = 0;
  if (!hasKey) {
    dlgCount = 3;
    dlgPages[0] = "The Great Maw has taken everything....";
    dlgPages[1] = "Whoever might you be, take this key to the door of the cave that holds it.";
    dlgPages[2] = "You got the Cave Key!";
    hasKey = true;
  } else if (bossDefeated) {
    dlgCount = 1;
    dlgPages[0] = "The Great Maw is gone. You have saved us!";
  } else {
    dlgCount = 1;
    dlgPages[0] = "The Great Maw waits behind the locked door. Be careful.";
  }
  state = STATE_DIALOGUE;
}


void startLockedMessage() {
  dlgSpeaker = "";
  dlgPage = 0;
  dlgCount = 1;
  dlgPages[0] = "The door is locked.";
  state = STATE_DIALOGUE;
}


// ---------- battle helpers ----------
int calcDamage(int atk, int def) {
  int d = atk - def + randomInt(5) - 2;
  return d < 1 ? 1 : d;
}


void showMessage(BattleState next) {
  afterMessage = next;
  bstate = BS_MESSAGE;
}


// Word-wraps text over several rows
void drawWrapped(int row, int maxRows, const char* s) {
  int len = strlen(s), pos = 0;
  for (int r = 0; r < maxRows && pos < len; r++) {
    int end = imin(pos + COLS, len);
    if (end < len) {
      int sp = end;
      while (sp > pos && s[sp] != ' ') sp--;
      if (sp > pos) end = sp;
    }
    char line[COLS + 1];
    int n = end - pos;
    memcpy(line, s + pos, n);
    line[n] = 0;
    gfxText(0, row + r, line);
    pos = end;
    while (s[pos] == ' ') pos++;
  }
}


void startBattle(int roamerIndex) {
  battleRoamer = roamerIndex;
  isBossFight = false;
  enemy = ENEMY_TYPES[roamers[roamerIndex].type];
  menuIndex = 0;
  snprintf(msg, sizeof(msg), "A wild %s appears!", enemy.name);
  state = STATE_BATTLE;
  showMessage(BS_CHOOSE);
}


void startBossBattle() {
  battleRoamer = -1;
  isBossFight = true;
  enemy = ENEMY_TYPES[E_SPIDER];
  menuIndex = 0;
  snprintf(msg, sizeof(msg), "The Great Maw descends!");
  state = STATE_BATTLE;
  showMessage(BS_CHOOSE);
}


// ---------- battle ----------
void playerAct(int choice) {
  switch (choice) {
    case 0: {  // Attack
      int d = calcDamage(player.atk, enemy.def);
      enemy.hp = imax(0, enemy.hp - d);
      snprintf(msg, sizeof(msg), "You hit for %d!", d);
      showMessage(enemy.hp <= 0 ? BS_WON : BS_ENEMY_TURN);
      break;
    }
    case 1: {  // Skill (3 MP)
      if (player.mp < 3) {
        snprintf(msg, sizeof(msg), "Not enough MP!");
        showMessage(BS_CHOOSE);
        break;
      }
      player.mp -= 3;
      int d = calcDamage(player.atk * 2, enemy.def);
      enemy.hp = imax(0, enemy.hp - d);
      snprintf(msg, sizeof(msg), "Power strike! %d dmg", d);
      showMessage(enemy.hp <= 0 ? BS_WON : BS_ENEMY_TURN);
      break;
    }
    case 2: {  // Item
      if (player.potions <= 0) {
        snprintf(msg, sizeof(msg), "No potions left!");
        showMessage(BS_CHOOSE);
        break;
      }
      player.potions--;
      int heal = imin(15, player.maxHp - player.hp);
      player.hp += heal;
      snprintf(msg, sizeof(msg), "Healed %d HP", heal);
      showMessage(BS_ENEMY_TURN);
      break;
    }
    case 3: {  // Run
      if (isBossFight) {
        snprintf(msg, sizeof(msg), "There is no escape!");
        showMessage(BS_ENEMY_TURN);
      } else if (randomInt(100) < 50) {
        snprintf(msg, sizeof(msg), "Got away safely!");
        showMessage(BS_FLED);
      } else {
        snprintf(msg, sizeof(msg), "Couldn't escape!");
        showMessage(BS_ENEMY_TURN);
      }
      break;
    }
  }
}


void enemyAct() {
  int d = calcDamage(enemy.atk, player.def);
  player.hp = imax(0, player.hp - d);
  snprintf(msg, sizeof(msg), "%s hits you for %d", enemy.name, d);
  showMessage(player.hp <= 0 ? BS_LOST : BS_CHOOSE);
}


void updateBattle() {
  switch (bstate) {
    case BS_CHOOSE:
      if (justPressed(B_LEFT) || justPressed(B_RIGHT)) menuIndex ^= 1;
      if (justPressed(B_UP)   || justPressed(B_DOWN))  menuIndex ^= 2;
      if (justPressed(B_A)) playerAct(menuIndex);
      break;


    case BS_MESSAGE:
      if (justPressed(B_A)) bstate = afterMessage;
      break;


    case BS_ENEMY_TURN:
      enemyAct();
      break;


    case BS_WON:
      if (isBossFight) {
        bossDefeated = true;
        snprintf(msg, sizeof(msg), "The Great Maw falls! The cave is safe.");
      } else {
        if (battleRoamer >= 0) roamers[battleRoamer].alive = false;   // enemy is gone
        snprintf(msg, sizeof(msg), "Victory! HP and MP restored.");
      }
      showMessage(BS_EXIT);
      break;


    case BS_LOST:
      snprintf(msg, sizeof(msg), "You fainted...");
      showMessage(BS_EXIT);
      break;


    case BS_FLED:
      // Move the enemy away so it doesn't instantly catch us again
      if (battleRoamer >= 0) placeRoamer(roamers[battleRoamer]);
      bstate = BS_EXIT;
      break;


    case BS_EXIT:
      isBossFight = false;
      if (player.hp <= 0) { newGame(); state = STATE_MENU; }
      else {
        player.hp = player.maxHp;   // full heal after every battle
        player.mp = player.maxMp;
        state = STATE_EXPLORE;
      }
      break;
  }
}


void drawBattle() {
  char buf[32];
  gfxClear();


  // Enemy art (right-aligned, up to 8 columns wide)
  for (int r = 0; r < 4; r++)
    if (enemy.art[r]) gfxText(COLS - (int)strlen(enemy.art[r]), r, enemy.art[r]);


  // Enemy name and HP bar (left side, max 12 columns wide)
  gfxText(0, 0, enemy.name);
  gfxBar(0, 1, 12, enemy.hp, enemy.maxHp);


  // Player HP
  snprintf(buf, sizeof(buf), "HP %d/%d", player.hp, player.maxHp);
  gfxText(0, 2, buf);
  gfxBar(0, 3, 12, player.hp, player.maxHp);


  for (int c = 0; c < COLS; c++) gfxTile(c, 4, '-');


  if (bstate == BS_CHOOSE) {
    for (int i = 0; i < 4; i++) {
      snprintf(buf, sizeof(buf), "%c%s", i == menuIndex ? '>' : ' ', MENU_LABELS[i]);
      gfxText((i % 2) * 11, 5 + i / 2, buf);
    }
    snprintf(buf, sizeof(buf), "Potions x%d", player.potions);
    gfxText(0, 7, buf);
    snprintf(buf, sizeof(buf), "MP %d", player.mp);
    gfxText(12, 7, buf);
  } else {
    drawWrapped(5, 3, msg);
  }
}


// ---------- dialogue ----------
void updateDialogue() {
  if (justPressed(B_A)) {
    dlgPage++;
    if (dlgPage >= dlgCount) state = STATE_EXPLORE;
  }
}


void drawDialogue() {
  gfxClear();
  if (dlgSpeaker[0]) gfxText(0, 0, dlgSpeaker);
  for (int c = 0; c < COLS; c++) gfxTile(c, 1, '-');
  drawWrapped(2, 5, dlgPages[dlgPage]);
  gfxText(17, 7, dlgPage + 1 < dlgCount ? "[A]>" : "[A]");
}


// ---------- exploration ----------
// Starts a battle if any roaming enemy touches the player
bool checkEncounters() {
  for (int i = 0; i < roamerCount; i++) {
    if (roamers[i].alive && touchingPlayer(roamers[i])) {
      startBattle(i);
      return true;
    }
  }
  return false;
}


// Switches map if the player stepped on an exit
bool checkExits() {
  const Exit* e = exitAt(px, py);
  if (e) {
    loadMap(e->toMap, e->toX, e->toY);
    return true;
  }
  return false;
}


// Each roamer takes a random step (or stays still)
void moveRoamers() {
  for (int i = 0; i < roamerCount; i++) {
    if (!roamers[i].alive) continue;
    int nx = roamers[i].x, ny = roamers[i].y;
    switch (randomInt(5)) {      // 0 = stay
      case 1: nx--; break;
      case 2: nx++; break;
      case 3: ny--; break;
      case 4: ny++; break;
    }
    if (!canStand(nx, ny)) continue;                    // wall, NPC or boss
    if (nx == px && ny == py) continue;                 // player's tile
    if (roamerAt(nx, ny, &roamers[i])) continue;        // another enemy
    roamers[i].x = nx;
    roamers[i].y = ny;
  }
}


void updateExplore() {
  // Player movement: one step per press
  int nx = px, ny = py;
  if (justPressed(B_LEFT))  nx--;
  if (justPressed(B_RIGHT)) nx++;
  if (justPressed(B_UP))    ny--;
  if (justPressed(B_DOWN))  ny++;


  if (nx != px || ny != py) {
    // Walking into the NPC talks to him
    if (npcAt(nx, ny)) { startNpcDialogue(); return; }


    // Walking into the boss starts the fight
    if (bossAt(nx, ny)) { startBossBattle(); return; }


    // Locked door without the key
    const Exit* e = exitAt(nx, ny);
    if (e && e->needsKey && !hasKey) { startLockedMessage(); return; }


    if (canStand(nx, ny)) {
      px = nx;
      py = ny;
      if (checkExits()) return;
      // First visit: the NPC speaks when you come next to him
      if (nextToNpc() && !hasKey) { startNpcDialogue(); return; }
      // Coming next to the boss starts the fight
      if (bossAdjacent()) { startBossBattle(); return; }
      if (checkEncounters()) return;
    }
  }


  // Enemies roam on a timer
  if (++enemyTick >= ENEMY_MOVE_FRAMES) {
    enemyTick = 0;
    moveRoamers();
    checkEncounters();
  }
}


void drawExplore() {
  const MapDef& m = MAPS[currentMap];
  gfxClear();


  for (int r = 0; r < ROWS; r++)
    for (int c = 0; c < COLS; c++)
      gfxTile(c, r, m.tiles[r][c] == '.' ? ' ' : m.tiles[r][c]);


  for (int i = 0; i < m.exitCount; i++)
    gfxTile(m.exits[i].x, m.exits[i].y, m.exits[i].sym ? m.exits[i].sym : 'D');


  if (m.hasNpc) gfxTile(m.npcX, m.npcY, '&');


  // Boss sprite: exactly 9 characters, centered on bossX
  if (m.hasBoss && !bossDefeated) gfxText(m.bossX - 4, m.bossY, "//(OooO)\\\\");


  for (int i = 0; i < roamerCount; i++)
    if (roamers[i].alive) gfxTile(roamers[i].x, roamers[i].y, '!');


  gfxTile(px, py, 'o');
}


void drawMenu() {
  gfxClear();
  gfxText(8, 2, "GAME");
  gfxText(4, 5, "PRESS ANY KEY");
}


// ---------- one frame ----------
void gameFrame() {
  updateInput();


  switch (state) {
    case STATE_MENU:
      if (anyJustPressed()) {
        randomSeed(micros());      // the moment of the first press is random enough
        state = STATE_EXPLORE;
      }
      break;
    case STATE_EXPLORE:
      updateExplore();
      break;
    case STATE_BATTLE:
      updateBattle();
      break;
    case STATE_DIALOGUE:
      updateDialogue();
      break;
  }


  // draw whatever state we ended up in
  switch (state) {
    case STATE_MENU:     drawMenu();     break;
    case STATE_EXPLORE:  drawExplore();  break;
    case STATE_BATTLE:   drawBattle();   break;
    case STATE_DIALOGUE: drawDialogue(); break;
  }
  gfxPresent();
}


// =====================================================================
//  ESP32 entry points
// =====================================================================
void setup() {
  platformInit();
  newGame();
}


void loop() {
  static unsigned long last = 0;


  pollButtons();                       // runs on every pass so no tar is lost


  unsigned long now = millis();
  if (now - last >= FRAME_MS) {
    last = now;
    gameFrame();
  } else {
    delay(1);
  }
}
