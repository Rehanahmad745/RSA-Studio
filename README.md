# RSA Project: Discrete Structures, Fall 2026

## Description

This project builds RSA from scratch in C++17 and then uses it to break a toy key.
All numbers fit in 64-bit `unsigned long long`, so no big-integer library is used.
Only `+ - * / %` are used on integers. There is no `__int128`, `pow`, GMP, Boost or OpenSSL.

- **Part A** (`computations.pdf`) is the handwritten number-theory work.
- **Part B** is the C++ implementation: modular multiplication and exponentiation,
  gcd and extended gcd, modular inverse, primality test, key generation,
  encryption and decryption of numbers and of text, and an attack on a small key.
- **UI bonus** is a web interface that runs on our own Part B code. It has four tabs:
  Keys, Message, Break a key and a Lab with one card for each function.

## Files

| File | Purpose |
|---|---|
| `rsa.h`, `rsa.cpp` | All functions B0 to B8 |
| `test_rsa.cpp` | Runs every assert from the project sheet (B9) |
| `demo.cpp` | Interactive demo: keys, encrypt, decrypt (B9) |
| `break_key.cpp` | Breaks the instructor's toy key (B10) |
| `rsa_cli.cpp` | Small command-line wrapper around `rsa.cpp` used by the UI |
| `server.py` | Tiny Python server that connects the web page to `rsa_cli` |
| `rsa_studio.html` | The web interface |

## How to build and run (Part B)

```
g++ -std=c++17 -O2 rsa.cpp test_rsa.cpp -o test_rsa
./test_rsa
```
Expected output: `All tests passed`

```
g++ -std=c++17 -O2 rsa.cpp demo.cpp -o demo
./demo
```
Example run:
```
Enter p q e: 43 59 13
Public key: n = 2537, e = 13
Private key: d = 937
Block size: 2 letters
Message: Stop!
Cleaned: STOP
Plaintext blocks: 1819 1415
Ciphertext: 2081 2182
Decrypted: STOP
```

```
g++ -std=c++17 -O2 rsa.cpp break_key.cpp -o break_key
./break_key
```

### Output of break_key (B10)

```
p = 1000003
q = 1000033
Private key d = 983264276609
Message: NUMBERTHEORYISFUNX
```

The message is "NUMBER THEORY IS FUN". The final X is the padding letter.
The attack works only because n is small. Trial division needs about 10^6 steps here
and about 10^308 steps for a real 2048-bit key.

## How to run the UI

The UI needs Python 3 (standard library only, nothing to install with pip) and a web browser.

1. Compile the C++ helper:
   ```
   g++ -std=c++17 -O2 rsa.cpp rsa_cli.cpp -o rsa_cli
   ```
   In Visual Studio, build a project containing only `rsa.cpp`, `rsa.h` and `rsa_cli.cpp`,
   then copy the exe next to `server.py` and name it `rsa_cli.exe`.
2. Put `server.py`, `rsa_studio.html` and `rsa_cli` (or `rsa_cli.exe`) in one folder.
3. Start the server from that folder:
   ```
   python server.py
   ```
4. Open `http://localhost:8000` in a browser.
   Do not open the HTML file by double-clicking it, because the page then cannot reach the C++ code.
5. Press Ctrl+C in the terminal to stop the server.

### How it works

```
browser page  ->  server.py  ->  rsa_cli (our rsa.cpp)  ->  result back to the page
```

Every result shown (keys, ciphertext, plaintext, the attack) is computed by our own C++ code.
JavaScript on the page only draws the step tables (Euclid steps, repeated squaring,
letters to numbers) so that each step can be seen.

### UI features

- **Keys:** enter p, q and e. Shows n, d, (p-1)(q-1), the block size and how d was found
  with the extended Euclidean algorithm. Errors come from the C++ code
  (for example "p and q must both be prime").
- **Message:** an animated flow from letters to numbers to blocks to ciphertext.
  Click a block to see its repeated-squaring table. Decrypt by pasting ciphertext blocks.
  A Speak button gives voice input in browsers that support speech recognition.
- **Break a key:** factors n by trial division, then recovers d and the message.
- **Lab:** one card for each of mul_mod, mod_exp, gcd, extended_gcd, mod_inverse,
  is_prime, encrypt, decrypt and block_size, each with sample numbers and its working.

## Limits

- p and q must be below 2^31, and every modulus must be below 2^63.
- Text is encoded with A = 00 to Z = 25. Other characters are dropped.
  Short messages are padded with the letter X.
- Errors are reported by throwing `std::invalid_argument`.

## Sources

- Rosen, *Discrete Mathematics and Its Applications*, sections 4.1 to 4.4 and 4.6.
- The two lecture slide sets on number theory for RSA.
- The UI was built with help from Claude (Anthropic's AI assistant), as the bonus rules allow.
  The core C++ project (Parts A and B) follows the original rules.
- The web pages use plain HTML, CSS and JavaScript with no framework.
  Fonts are loaded from Google Fonts. The voice button uses the browser's Web Speech API.
- `server.py` uses only Python's standard library (`http.server`, `json`, `subprocess`, `os`).