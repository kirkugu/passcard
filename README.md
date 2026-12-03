# PASS CARD

![Bash](https://img.shields.io/badge/Language-Bash-4EAA25?logo=gnubash&logoColor=white) ![Linux](https://img.shields.io/badge/Platform-Linux-blue?logo=linux&logoColor=white) ![WSL](https://img.shields.io/badge/Platform-Windows_WSL-0078D4) ![Offline](https://img.shields.io/badge/Operation-100%25_Offline-green) ![PNG](https://img.shields.io/badge/Output-PNG-blue)  ![Card Size](https://img.shields.io/badge/Card_Size-CR80-lightgrey)  
![Free](https://img.shields.io/badge/Cost-Free-green) ![Privacy](https://img.shields.io/badge/Privacy-Local_Generation-green) ![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)

### An Offline Password Reference Card

Create unique, wallet-sized password reference cards without relying on an online service, browser extension, or password database.

Pass Card is a lightweight Bash program that uses ImageMagick to generate a printable QWERTY-style card containing randomized character mappings and a randomized base code. Combine the card with a personal secret and a website name to create passwords that you can reconstruct whenever you need them.

The program runs locally. Once your card is printed, no computer, Internet connection, or electronic device is required to reconstruct a password.

## Features

- **One, two, or three randomized characters per key, stacked vertically**.
- Completely offline generation using `/dev/urandom`.
- Familiar QWERTY keyboard layout containing all 26 letters.
- Configurable base code length of 5 to 15 characters (default: 8).
- Uppercase letters, lowercase letters, numbers, and special characters in the randomized mappings.
- Selected visually ambiguous characters excluded from the character pool.
- Credit-card-sized PNG image output at 600 DPI.
- No account registration, cloud storage, or password database.
- ImageMagick 6 (`convert`) and 7 (`magick`) command detection.
- Written in Bash using standard GNU/Linux utilities.

## How It Works
<img src="https://ugu.com/passcard/samples/chars-1.jpg" height=250>
	
Each Pass Card has two components:

1.  **Keyboard:** Each letter has one or more randomly assigned characters.
2.  **Base code:** A random string printed inside the space bar.

The third component is a personal secret that you memorize and never write on the card.

One simple way to use the card is:

```
Base Code + Personal Secret + Encoded Website Name
```

### Example

Suppose your card has a base code of `W$3fT9yv`, and your personal secret is `Tiger`.

To create a password for Amazon, locate each letter of `AMAZON` on your card and substitute its assigned character.

| Website letter | A   | M   | A   | Z   | O   | N   |
| --- | --- | --- | --- | --- | --- | --- |
| Card character | J   | d   | J   | h   | K   | +   |

Combine the three components:

```
Base code:       W$3fT9yv
Personal secret: Tiger
Encoded website: JdJhK+

Password:        W$3fT9yvTigerJdJhK+
```

This example is for demonstration only. Never use the example base code, secret, or password for an actual account. Choose a strong, randomly generated personal secret instead of a common word.

### Using Multiple Characters Per Key

<img src="https://ugu.com/passcard/samples/chars-3.jpg" height=250>

With two or three characters per key, you can use a private selection rule instead of always selecting the first character.

For example, with three characters per key, a repeating sequence of `321` tells you to select the second, third, and first characters in succession.

| Website letter | A   | M   | A   | Z   | O   | N   |
| --- | --- | --- | --- | --- | --- | --- |
| Character position | 3   | 2   | 1   | 3   | 2   | 1   |
| Card character | Q   | J   | J   | N   | V   | +   |

Use the same rule whenever you reconstruct that password. Characters within each individual key are unique, but characters may repeat across different keys.

This adds flexibility and can obscure simple repeated-letter patterns, but it is not a cryptographic security improvement that guarantees resistance to password guessing.

### Establish Your Own Rules

Decide how you will normalize website names (for example, use the registered domain name without its extension), select character positions, and combine the components. Keep your rules consistent and private.

Different services may impose password length or character restrictions. If a password must be changed, a private versioning convention or a separately generated password may be necessary. The script does not track passwords, website names, or password changes.

## Requirements

- Linux with Bash (`/bin/bash`).
- ImageMagick 6 or 7.
- GNU coreutils.
- DejaVu fonts.
- Access to `/dev/urandom`.

### Debian / Ubuntu / Windows (WSL)

```
sudo apt update
sudo apt install imagemagick coreutils fonts-dejavu-core
```

No root privileges are required to run Pass Card itself.

## Installation

Download `passcard` from this repository and make it executable:

```
chmod 755 passcard
```

Generate your first card:

```
./passcard
```

The default output is `passcard.png`, created in the current working directory.

## Usage

```text
Usage: ./passcard.sh [options] [output-name]

    --chars N         Characters per key (1, 2, or 3)
                      Default: 1
    --base-length N   Base code length (5 through 15)
                      Default: 8
    -h, --help        Display usage information
```

Options can be supplied in any order. The output name can be supplied with or without the `.png` extension.

### Examples

```bash
# Default card: one character per key, eight-character base code, output passcard.png
./passcard

# Default card: one character per key, eight-character base code, output mycard.png
./passcard mycard
# Two characters per key
./passcard --chars 2

# Three characters per key
./passcard --chars 3

# Twelve-character base code
./passcard --base-length 12

# Three characters per key and a fifteen-character base code
./passcard --chars 3 --base-length 15

# Custom output filename
./passcard --chars 3 --base-length 12 mycard

# Display usage information
./passcard --help
```

The custom filename example creates `mycard.png`.

Each generation creates a new randomized card. Generating another card does not reproduce an existing card or its passwords.

> **Important:** The current script removes `passcard.png` from the working directory at startup, even when a custom filename or `--help` is used. Existing custom output files are protected against overwriting. Preserve any card you rely on under a different filename in a secure location before running the script again.

## Card Specifications

| Property | Value |
| --- | --- |
| Physical width | 85.60 mm (3.370 in) |
| Physical height | 53.98 mm (2.125 in) |
| Image dimensions | 2022 x 1275 pixels |
| Print resolution | 600 DPI |
| Image format | PNG, 8-bit RGB, no transparency |
| Keyboard layout | QWERTY, A-Z |
| Characters per key | 1, 2, or 3 |
| Total mapped characters | 26, 52, or 78 |
| Base code length | 5-15 characters |
| Default base code length | 8 characters |
| Output file permissions | 755 |

Physical dimensions are approximate when represented as whole pixels.

## Printing Your Pass Card

1.  Open the generated PNG in an image viewer or printing application.
2.  Set the print scale to Actual Size or 100%.
3.  Disable Fit to Page and automatic image scaling.
4.  If the application ignores PNG resolution metadata, manually set the print dimensions to 85.60 x 53.98 mm.
5.  Measure the printed card before trimming it to size.
6.  Use clear shipping tape on the front and back of the Pass Card to protect it.

The card can be printed on paper or cardstock and carried in a wallet. Laminating the card is optional. Avoid public printers and online printing services for cards used with real accounts.

## Customization

The script supports environment variables for the fonts:

| Variable | Default font |
| --- | --- |
| `CARD_FONT` | `DejaVu-Sans-Mono` |
| `KEY_FONT` | `DejaVu-Serif-Bold` |
| `LABEL_FONT` | `DejaVu-Sans-Bold` |

For example:

```
KEY_FONT=DejaVu-Sans-Mono-Bold ./passcard.sh --chars 3 mycard
```

The base code uses `DejaVu-Sans-Mono-Bold` directly in the script. Additional appearance settings, including colors, character sizes, and key spacing, can be adjusted in the source code.

## Security Considerations

Pass Card is an offline password reference tool, not an encrypted password manager or a cryptographic password derivation function.

Its random character mappings and base code are generated using GNU `shuf` with `/dev/urandom` as its randomness source. Characters are selected without replacement within each key and within the base code. The program does not ask for your personal secret or website names, and does not generate or store your complete account passwords.

There are important limitations:

- **Shared patterns:** Passwords created using the same card and secret can share predictable components. An attacker who obtains one or more plaintext passwords may infer the rules or recover parts of the mapping and predict other passwords.
- **Physical access:** Anyone who obtains the card can read its mappings and base code. The memorized secret is not a guarantee against compromise.
- **Digital exposure:** The PNG is not encrypted. The current script sets permissions to `600`, meaning other local users cannot read it. Restrict access and secure the containing directory.
- **Local processing:** The card's characters are passed to ImageMagick as command-line arguments and may be visible to local process inspection while rendering.
- **Recovery:** Losing the card without a secure backup may prevent you from reconstructing passwords. A new card will not recover the old mappings.

Keep your card, personal secret, and backups separate and protected. Never publish a card used for actual accounts, including in Git commits, screenshots, or issue reports. If a card or related password is compromised, consider the other passwords derived from it potentially exposed and rotate them.

Use multifactor authentication wherever possible. For sensitive accounts, prefer passkeys or independently generated random passwords stored in a reputable password manager. Pass Card is intended as a convenient manual reference method, not a replacement for these stronger approaches.

## Troubleshooting

**ImageMagick is not installed:** Install the required packages listed above.

**Output already exists:** Choose a different custom output filename, or securely relocate the existing card before generating a new one.

**Font errors:** Install the DejaVu fonts and verify the configured fonts are available to ImageMagick.

**Printed card is too large or too small:** Disable automatic print scaling and specify the physical dimensions manually if necessary.

## Contributions

Bug reports, suggestions, and improvements are welcome. When reporting a rendering issue, include your Linux distribution, Bash version, ImageMagick version, and command-line options. Use a disposable demonstration card rather than a card used for real passwords.


## Acknowledgments

Pass Card follows the general concept of a physical QWERTY-style password reference card, with locally generated mappings and configurable character counts and base code lengths.

## Contact

passcard-support (at) ugu (dot) com
