**Unofficial test version of PiLight for the Mecpow X1 dual laser** (10 W blue + 2 W infrared), for Windows. Based on
PiLight 0.29.1. Not made or endorsed by Mecpow or by PiLight's author. For any other laser, use the
[official PiLight](https://pilight.app).

Tried by one person on one X1: blue, infrared, the exhaust fan, Stop and a USB webcam work.

**New in v8:** a USB webcam over the bed no longer freezes or gets lost while it's being aligned, and you can choose its
picture size. If you aligned a webcam with v7, align it again.

**Before you burn**
- The infrared beam is **invisible**. Wear glasses for both 455 nm and 1064 nm, and keep the lid closed.
- PiLight **doesn't watch the X1's lid sensor**: don't count on it to stop the laser.
- Never leave the laser alone. Start with a small job at 5 % power on scrap, and check that Stop works.

**To use it**
- No installation: download the .exe below and start it. Windows may warn you, because the file isn't signed.
- Enter the [settings for the X1](https://github.com/pragamichele/PiLight-Mecpow-X1#settings-for-the-x1).
- If PiLight offers an update, **don't install it**: it would be the official version, without the X1 changes.

---

**In italiano:** versione di prova **non ufficiale** di PiLight per la Mecpow X1 a doppio laser, per Windows.
- Il raggio infrarosso è **invisibile**: usa occhiali adatti a 455 nm e 1064 nm e tieni il coperchio chiuso.
- PiLight **non controlla il sensore del coperchio**: non contare su quello per fermare il laser.
- Non lasciare mai il laser da solo. Inizia con un lavoro piccolo al 5 % su uno scarto e controlla che **Ferma** funzioni.
- Non si installa: scarica l'.exe e avvialo. Windows può mostrare un avviso, perché il file non è firmato.
- **Novità della v8:** la webcam USB non si blocca e non si perde più durante l'allineamento, e se ne può scegliere la
  risoluzione. Se l'avevi allineata con la v7, rifai l'allineamento.
- Se PiLight propone un aggiornamento, **non installarlo**: sarebbe la versione ufficiale, senza le modifiche per la X1.

Built by GitHub from this repository's code, under the same licenses as PiLight (MIT or Apache-2.0).
