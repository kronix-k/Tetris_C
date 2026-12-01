/*
 * Tetris - bahasa C + raylib
 *
 * Kontrol : Kiri/Kanan (A/D)  geser
 *           Atas atau X (W)   putar searah jarum jam
 *           Z                 putar berlawanan jarum jam
 *           Bawah (S)         turun cepat
 *           SPASI             jatuhkan langsung (hard drop)
 *           P                 jeda
 *           ENTER             main lagi setelah game over
 *
 * Compile (Linux)  : gcc tetris.c -o tetris -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
 * Compile (macOS)  : gcc tetris.c -o tetris -lraylib -framework OpenGL -framework Cocoa -framework IOKit
 * Compile (Windows): gcc tetris.c -o tetris.exe -lraylib -lopengl32 -lgdi32 -lwinmm
 */

#include "raylib.h"

#define W        10          /* lebar papan (kolom) */
#define H        20          /* tinggi papan (baris) */
#define CELL     30          /* ukuran satu kotak (piksel) */
#define PANEL    200         /* lebar panel info di kanan */
#define SCREEN_W (W * CELL + PANEL)
#define SCREEN_H (H * CELL)

typedef struct {
    int x, y;
} Point;

/* Urutan: I, O, T, S, Z, J, L */
static const int SIZE[7] = {4, 2, 3, 3, 3, 3, 3};

/* Posisi 4 kotak tiap bentuk di dalam kotak pembatasnya (rotasi 0) */
static const Point BASE[7][4] = {
    {{0, 1}, {1, 1}, {2, 1}, {3, 1}},  /* I */
    {{0, 0}, {1, 0}, {0, 1}, {1, 1}},  /* O */
    {{1, 0}, {0, 1}, {1, 1}, {2, 1}},  /* T */
    {{1, 0}, {2, 0}, {0, 1}, {1, 1}},  /* S */
    {{0, 0}, {1, 0}, {1, 1}, {2, 1}},  /* Z */
    {{0, 0}, {0, 1}, {1, 1}, {2, 1}},  /* J */
    {{2, 0}, {0, 1}, {1, 1}, {2, 1}},  /* L */
};

static const Color COLORS[7] = {SKYBLUE, YELLOW, PURPLE, GREEN, RED, BLUE, ORANGE};
static const int LINE_SCORE[5] = {0, 100, 300, 500, 800};

static int   board[H][W];            /* 0 = kosong, 1..7 = jenis balok */
static int   cur, curRot, curX, curY;
static int   nextType;
static int   bag[7], bagPos = 7;
static int   score, lines, level, best = 0;
static bool  gameOver, paused;
static float dropTimer;
static float hTimer;
static int   hDir;

/* ---------- Logika balok ---------- */

static void GetCells(int type, int rot, Point out[4]) {
    int s = SIZE[type];
    for (int i = 0; i < 4; i++) {
        Point p = BASE[type][i];
        for (int r = 0; r < rot; r++) {   /* putar 90 derajat searah jarum jam */
            int nx = s - 1 - p.y;
            int ny = p.x;
            p.x = nx;
            p.y = ny;
        }
        out[i] = p;
    }
}

static bool Valid(int type, int rot, int px, int py) {
    Point c[4];
    GetCells(type, rot, c);
    for (int i = 0; i < 4; i++) {
        int x = px + c[i].x;
        int y = py + c[i].y;
        if (x < 0 || x >= W || y >= H) return false;
        if (y >= 0 && board[y][x]) return false;
    }
    return true;
}

/* 7-bag: setiap 7 balok pasti berisi satu dari tiap jenis, jadi lebih adil */
static int NextFromBag(void) {
    if (bagPos >= 7) {
        for (int i = 0; i < 7; i++) bag[i] = i;
        for (int i = 6; i > 0; i--) {
            int j = GetRandomValue(0, i);
            int t = bag[i];
            bag[i] = bag[j];
            bag[j] = t;
        }
        bagPos = 0;
    }
    return bag[bagPos++];
}

static void Spawn(void) {
    cur = nextType;
    nextType = NextFromBag();
    curRot = 0;
    curX = (W - SIZE[cur]) / 2;
    curY = 0;
    if (!Valid(cur, curRot, curX, curY)) {
        gameOver = true;
        if (score > best) best = score;
    }
}

static void ClearLines(void) {
    int cleared = 0;
    for (int y = H - 1; y >= 0; y--) {
        bool full = true;
        for (int x = 0; x < W; x++) {
            if (!board[y][x]) {
                full = false;
                break;
            }
        }
        if (full) {
            for (int yy = y; yy > 0; yy--)
                for (int x = 0; x < W; x++) board[yy][x] = board[yy - 1][x];
            for (int x = 0; x < W; x++) board[0][x] = 0;
            cleared++;
            y++;   /* cek ulang baris yang sama karena isinya sudah turun */
        }
    }
    if (cleared > 0) {
        score += LINE_SCORE[cleared] * (level + 1);
        lines += cleared;
        level = lines / 10;
        if (score > best) best = score;
    }
}

static void LockPiece(void) {
    Point c[4];
    GetCells(cur, curRot, c);
    for (int i = 0; i < 4; i++) {
        int x = curX + c[i].x;
        int y = curY + c[i].y;
        if (y >= 0) board[y][x] = cur + 1;
    }
    ClearLines();
    Spawn();
    dropTimer = 0.0f;
}

static bool TryMove(int dx, int dy) {
    if (Valid(cur, curRot, curX + dx, curY + dy)) {
        curX += dx;
        curY += dy;
        return true;
    }
    return false;
}

static void TryRotate(int dir) {
    int newRot = (curRot + dir + 4) % 4;
    static const int kicks[5] = {0, -1, 1, -2, 2};   /* geser sedikit jika menabrak dinding */
    for (int i = 0; i < 5; i++) {
        if (Valid(cur, newRot, curX + kicks[i], curY)) {
            curRot = newRot;
            curX += kicks[i];
            return;
        }
    }
}

static void HardDrop(void) {
    while (TryMove(0, 1)) score += 2;
    LockPiece();
}

static void ResetGame(void) {
    for (int y = 0; y < H; y++)
        for (int x = 0; x < W; x++) board[y][x] = 0;
    score = lines = level = 0;
    gameOver = paused = false;
    dropTimer = 0.0f;
    hDir = 0;
    bagPos = 7;
    nextType = NextFromBag();
    Spawn();
}

/* ---------- Input & update ---------- */

static void Update(float dt) {
    /* geser kiri/kanan dengan auto-repeat saat ditahan */
    int want = 0;
    if (IsKeyDown(KEY_RIGHT) || IsKeyDown(KEY_D)) want += 1;
    if (IsKeyDown(KEY_LEFT)  || IsKeyDown(KEY_A)) want -= 1;

    if (want == 0) {
        hDir = 0;
    } else if (want != hDir) {
        hDir = want;
        TryMove(want, 0);
        hTimer = 0.17f;
    } else {
        hTimer -= dt;
        if (hTimer <= 0.0f) {
            TryMove(want, 0);
            hTimer = 0.05f;
        }
    }

    if (IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W) || IsKeyPressed(KEY_X)) TryRotate(1);
    if (IsKeyPressed(KEY_Z)) TryRotate(-1);

    if (IsKeyPressed(KEY_SPACE)) {
        HardDrop();
        return;
    }

    /* gravitasi: makin tinggi level, makin cepat */
    float interval = 0.8f - level * 0.07f;
    if (interval < 0.08f) interval = 0.08f;

    bool soft = IsKeyDown(KEY_DOWN) || IsKeyDown(KEY_S);
    float threshold = (soft && interval > 0.04f) ? 0.04f : interval;

    dropTimer += dt;
    if (dropTimer >= threshold) {
        dropTimer -= threshold;
        if (TryMove(0, 1)) {
            if (soft) score += 1;
        } else {
            LockPiece();
        }
    }
}

/* ---------- Gambar ---------- */

static void DrawBlock(int px, int py, int size, Color c) {
    DrawRectangle(px, py, size, size, c);
    DrawRectangle(px + 3, py + 3, size - 6, size - 6, Fade(WHITE, 0.15f));
    DrawRectangleLines(px, py, size, size, Fade(BLACK, 0.5f));
}

static void DrawCenteredText(const char *text, int cx, int y, int fontSize, Color color) {
    DrawText(text, cx - MeasureText(text, fontSize) / 2, y, fontSize, color);
}

static void Draw(void) {
    BeginDrawing();
    ClearBackground((Color){18, 20, 26, 255});

    /* papan */
    for (int y = 0; y < H; y++) {
        for (int x = 0; x < W; x++) {
            Color bg = ((x + y) % 2 == 0) ? (Color){26, 29, 37, 255} : (Color){22, 25, 32, 255};
            DrawRectangle(x * CELL, y * CELL, CELL, CELL, bg);
            if (board[y][x]) DrawBlock(x * CELL, y * CELL, CELL, COLORS[board[y][x] - 1]);
        }
    }

    if (!gameOver) {
        Point c[4];
        GetCells(cur, curRot, c);

        /* bayangan (ghost) tempat balok akan mendarat */
        int gy = curY;
        while (Valid(cur, curRot, curX, gy + 1)) gy++;
        for (int i = 0; i < 4; i++) {
            DrawRectangle((curX + c[i].x) * CELL, (gy + c[i].y) * CELL, CELL, CELL,
                          Fade(COLORS[cur], 0.25f));
        }

        /* balok yang sedang jatuh */
        for (int i = 0; i < 4; i++) {
            DrawBlock((curX + c[i].x) * CELL, (curY + c[i].y) * CELL, CELL, COLORS[cur]);
        }
    }

    /* panel info */
    int px = W * CELL;
    int cx = px + PANEL / 2;
    DrawRectangle(px, 0, PANEL, SCREEN_H, (Color){30, 34, 44, 255});
    DrawCenteredText("TETRIS", cx, 15, 30, RAYWHITE);

    DrawCenteredText("SELANJUTNYA", cx, 65, 16, LIGHTGRAY);
    DrawRectangle(px + 40, 90, 120, 90, (Color){18, 20, 26, 255});
    {
        Point n[4];
        GetCells(nextType, 0, n);
        int s = 22;
        int ox = px + 40 + (120 - SIZE[nextType] * s) / 2;
        int oy = 90 + (90 - SIZE[nextType] * s) / 2;
        for (int i = 0; i < 4; i++) {
            DrawBlock(ox + n[i].x * s, oy + n[i].y * s, s, COLORS[nextType]);
        }
    }

    DrawCenteredText("SKOR", cx, 205, 16, LIGHTGRAY);
    DrawCenteredText(TextFormat("%d", score), cx, 225, 26, RAYWHITE);
    DrawCenteredText("TERBAIK", cx, 265, 16, LIGHTGRAY);
    DrawCenteredText(TextFormat("%d", best), cx, 285, 22, GOLD);
    DrawCenteredText("BARIS", cx, 325, 16, LIGHTGRAY);
    DrawCenteredText(TextFormat("%d", lines), cx, 345, 22, RAYWHITE);
    DrawCenteredText("LEVEL", cx, 385, 16, LIGHTGRAY);
    DrawCenteredText(TextFormat("%d", level + 1), cx, 405, 22, RAYWHITE);

    DrawText("Kiri/Kanan : geser", px + 15, 460, 14, GRAY);
    DrawText("Atas / X   : putar", px + 15, 480, 14, GRAY);
    DrawText("Z          : putar balik", px + 15, 500, 14, GRAY);
    DrawText("Bawah      : turun cepat", px + 15, 520, 14, GRAY);
    DrawText("Spasi      : jatuhkan", px + 15, 540, 14, GRAY);
    DrawText("P          : jeda", px + 15, 560, 14, GRAY);

    /* overlay */
    if (gameOver || paused) {
        DrawRectangle(0, 0, W * CELL, SCREEN_H, (Color){0, 0, 0, 170});
        int bc = (W * CELL) / 2;
        if (gameOver) {
            DrawCenteredText("GAME OVER", bc, SCREEN_H / 2 - 40, 36, RAYWHITE);
            DrawCenteredText("Tekan ENTER untuk main lagi", bc, SCREEN_H / 2 + 10, 16, LIGHTGRAY);
        } else {
            DrawCenteredText("JEDA", bc, SCREEN_H / 2 - 20, 36, RAYWHITE);
            DrawCenteredText("Tekan P untuk lanjut", bc, SCREEN_H / 2 + 25, 16, LIGHTGRAY);
        }
    }

    EndDrawing();
}

int main(void) {
    InitWindow(SCREEN_W, SCREEN_H, "Tetris C");
    SetTargetFPS(60);
    ResetGame();

    while (!WindowShouldClose()) {
        if (gameOver) {
            if (IsKeyPressed(KEY_ENTER)) ResetGame();
        } else {
            if (IsKeyPressed(KEY_P)) paused = !paused;
            if (!paused) Update(GetFrameTime());
        }
        Draw();
    }

    CloseWindow();
    return 0;
}
