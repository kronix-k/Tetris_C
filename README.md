# Koleksi Game Sederhana 🎮

Tiga game klasik yang dibuat untuk belajar pemrograman game, dua di antaranya dengan **C + [raylib](https://www.raylib.com/)** dan satu dengan **Rust + [macroquad](https://macroquad.rs/)**.

| Game | Bahasa | Library | Folder / File |
|---|---|---|---|
| Snake | C | raylib | `c/snake.c` |
| Tetris | C | raylib | `c/tetris.c` |
| Breakout | Rust | macroquad | `breakout-rs/` |

## Struktur Proyek

```
.
├── c/
│   ├── snake.c
│   └── tetris.c
├── breakout-rs/
│   ├── Cargo.toml
│   └── src/
│       └── main.rs
├── .gitignore
└── README.md
```

---

## Game dalam C (Snake dan Tetris)

### Prasyarat

- Compiler C (GCC atau Clang)
- Library raylib

**Linux (Ubuntu/Debian)**
```bash
sudo apt install libraylib-dev
```
> Jika paket tidak tersedia di versi distro kamu, build dari sumbernya di [github.com/raysan5/raylib](https://github.com/raysan5/raylib).

**macOS**
```bash
brew install raylib
```

**Windows**

Gunakan [installer raylib](https://github.com/raysan5/raylib/releases), yang sudah menyertakan compiler w64devkit.

### Compile dan Jalankan

Ganti `snake` dengan `tetris` untuk game satunya.

**Linux**
```bash
gcc c/snake.c -o snake -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
./snake
```

**macOS**
```bash
gcc c/snake.c -o snake -lraylib -framework OpenGL -framework Cocoa -framework IOKit
./snake
```

**Windows**
```bash
gcc c/snake.c -o snake.exe -lraylib -lopengl32 -lgdi32 -lwinmm
snake.exe
```

### Snake

Gerakkan ular untuk memakan kotak merah. Setiap makanan menambah 10 poin dan memanjangkan ular. Hindari dinding dan badan sendiri. Ular makin cepat seiring skor naik.

| Tombol | Fungsi |
|---|---|
| Panah / W A S D | Menggerakkan ular |
| SPASI / ENTER | Main lagi setelah game over |
| ESC | Keluar |

### Tetris

Susun balok yang jatuh untuk membentuk baris penuh. Fitur: sistem 7-bag, rotasi dua arah dengan wall kick, bayangan (ghost piece), hard drop, dan level yang naik tiap 10 baris.

| Tombol | Fungsi |
|---|---|
| Kiri / Kanan (A / D) | Geser balok |
| Atas / X (W) | Putar searah jarum jam |
| Z | Putar berlawanan jarum jam |
| Bawah (S) | Turun cepat |
| SPASI | Jatuhkan langsung (hard drop) |
| P | Jeda |
| ENTER | Main lagi setelah game over |
| ESC | Keluar |

Skor baris: 1 baris = 100, 2 = 300, 3 = 500, 4 = 800, dikali (level + 1).

---

## Game dalam Rust (Breakout)

### Prasyarat

- Rust dan Cargo, instal lewat [rustup.rs](https://rustup.rs/)
- Linux saja: beberapa paket sistem untuk window dan grafis

```bash
sudo apt install pkg-config libx11-dev libxi-dev libgl1-mesa-dev libasound2-dev
```

### Jalankan

```bash
cd breakout-rs
cargo run --release
```

### Cara Bermain

Pantulkan bola dengan paddle untuk menghancurkan semua balok. Arah pantulan bergantung pada bagian paddle yang terkena bola: ujung paddle membuat bola memantul lebih miring. Kamu punya 3 nyawa. Saat semua balok habis, level naik dengan baris balok dan kecepatan bola yang bertambah.

| Tombol | Fungsi |
|---|---|
| Kiri / Kanan (A / D) | Menggerakkan paddle |
| SPASI | Meluncurkan bola |
| P | Jeda |
| ENTER / SPASI | Main lagi setelah game over |
| ESC | Keluar |

---

## Ide Pengembangan

- Menyimpan skor tertinggi ke file
- Efek suara dan musik
- Menu awal dan pilihan tingkat kesulitan
- Snake: mode tembus dinding (wrap-around)
- Tetris: fitur hold piece dan pratinjau beberapa balok berikutnya
- Breakout: power-up (paddle lebih lebar, bola ganda) dan balok yang butuh beberapa pukulan

## Lisensi

Proyek ini dirilis di bawah lisensi MIT. Silakan pakai dan modifikasi sesuka hati.
