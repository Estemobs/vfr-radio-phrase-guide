<p align="center">
  <img src="screenshots/banner.png" alt="VFR Radio Phrase Guide" width="100%">
</p>

<p align="center">
  <a href="https://estemobs.github.io/vfr-radio-phrase-guide/"><img alt="Online demo" src="https://img.shields.io/badge/demo-online-0066cc?style=for-the-badge"></a>
  <img alt="License" src="https://img.shields.io/badge/license-MIT-004a99?style=for-the-badge">
  <img alt="French and English" src="https://img.shields.io/badge/languages-FR%20%2F%20EN-dc3545?style=for-the-badge">
</p>

<p align="center">
  <b>👉 <a href="https://estemobs.github.io/vfr-radio-phrase-guide/">estemobs.github.io/vfr-radio-phrase-guide</a> 👈</b>
</p>

## Preview

<table>
<tr>
<td align="center" width="33%"><img src="screenshots/home.png" alt="Home screen"><br><sub>Home</sub></td>
<td align="center" width="33%"><img src="screenshots/unicom.png" alt="UNICOM generator"><br><sub>UNICOM</sub></td>
<td align="center" width="33%"><img src="screenshots/atc.png" alt="ATC generator"><br><sub>ATC</sub></td>
</tr>
</table>

# VFR Radio Phrase Guide (UNICOM)

## Description

This project is an interactive generator for VFR radio phrases for self-information (UNICOM), designed for VFR pilots in France and internationally.  
It allows you to quickly generate standard radio calls for each flight phase, in French or English, with clear explanations and special cases (go-around, destination change, mayday, etc.).

## Features

- Automatic generation of radio phrases based on your parameters (airports, runway, altitude, etc.)
- Choice of site language (French/English) and radio communication language (French/English)
- Detailed explanations for each step and special situation
- "Optional" category for special situations (radio check, destination change, go-around, mayday, etc.)
- Simple interface accessible from any browser

The French radio phrases and the French interface are part of the tool: they stay in French on purpose.

## Installation

1. **Clone the repository or download the files**
   ```bash
   git clone <repo-url>
   ```
   or download and extract the ZIP archive.

2. **Open the project**
   - Open the project folder in your editor or file manager.

3. **Launch the application**
   - Open the `index.html` file in your preferred web browser (no additional installation required).

## Usage

1. **Fill in the form fields**:
   - Callsign (optional, a default callsign will be used if left blank)
   - Departure and arrival (airport names)
   - Runway, heading, altitude, downwind (left/right), parking spot

2. **Choose the site language and radio communication language**:
   - Use the buttons at the top of the page to switch between French and English.

3. **Click "Generate radio phrases"**:
   - The standard phrases will be displayed, organized by flight phase and with explanations.
   - An "Optional / Special situations" section provides calls for special cases (radio check, destination change, go-around, touch & go, full stop, emergency).

## Example situations covered

- Departure: engine start, taxi, backtrack, takeoff
- Enroute: leaving the area, position report
- Arrival: 10 NM, downwind, base, final, runway vacated, taxi to parking
- Optional: radio check, destination change, go-around, touch & go, full stop, mayday

## Roadmap

- [x] Online deployment (GitHub Pages)
- [x] Installable PWA mode, for offline use in flight

## Contributing

Contributions are welcome!  
Feel free to suggest improvements, fix bugs, or add new radio cases.

1. Fork the project
2. Create a branch for your feature (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -am 'Add my feature'`)
4. Push the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## License

This project is open-source, under the MIT license.

---

**Author:**  
Developed to help VFR pilots prepare and standardize their radio communications in self-information/UNICOM.
