# 🌙 Mafija

Web verzija društvene igre **Mafija** za igranje uživo, sa telefona. Jedan telefon je narator koji naglas vodi noć, a svaki igrač na svom telefonu dobija tajnu ulogu i bira dodirom.

Nema instalacije, naloga ni servera. Otvori link, napravi sobu i igraj.

**▶ Igraj:** https://milicabosancic1.github.io/mafija/

---

## Kako se igra

1. **Narator otvara sobu.** Bilo koji telefon može biti narator: bira broj igrača, broj mafijaša i da li igra dama. Doktor i policajac su uvek u igri. Narator može i sam da igra.
2. **Igrači ulaze.** Skeniraju QR kod ili upišu kod sobe od 5 slova i svoje ime.
3. **Uloge se dele nasumično.** Svako vidi samo svoju ulogu. Mafija i dama vide ko je u njihovom timu.
4. **Noć.** Narator naglas vodi igru, a igrač čija je uloga na redu bira jednim dodirom na svom telefonu:
   - 🔪 **Mafija** bira koga ubija
   - 💋 **Dama** (budi se sa mafijom) bira koga ućutkuje za sledeći dan
   - 🩺 **Doktor** bira koga leči
   - 🕵️ **Policajac** bira koga proverava i odmah vidi 🟢 *pogodak* ili 🔴 *nije mafija*
5. **Jutro.** Narator objavljuje ko je ubijen (ili da je doktor nekoga spasio) i ko danas ne sme da govori.
6. **Glasanje.** Svako živ glasa na svom telefonu za jednog igrača ili za *Preskoči*.
   - Nerešeno → glasanje se ponavlja samo između izjednačenih
   - Većina za *Preskoči* → niko ne izlazi
7. **Kraj.** Grad pobeđuje kad ne ostane nijedan mafijaš. Mafija pobeđuje kad je izjednačena sa ostalima (1 na 1, 2 na 2…). Na kraju svi vide sve uloge i ceo tok igre.

## Mogućnosti

- 📱 Igra za više telefona, sa narator telefonom koji govori naglas (srpski, hrvatski ili bosanski glas uređaja)
- 🔒 Svaki telefon dobija samo svoju ulogu, tuđe uloge se ne šalju
- 🔗 QR kod i link za brz ulazak u sobu
- 🔄 Automatsko ponovno povezivanje ako se veza prekine
- ⏱️ Podesivo vreme čekanja noću, da se po brzini ne otkrije ko je ko
- 🎭 Opcija da se otkrije uloga izbačenog igrača
- 📜 Istorija igre na kraju (ko je koga ubio, lečio, proverio)

## Tehnologija

- Jedan `index.html`: HTML, CSS i čist JavaScript, bez build koraka
- [PeerJS](https://peerjs.com/) (WebRTC) za direktnu vezu između telefona; besplatni PeerJS server služi samo da se telefoni pronađu
- Web Speech API za glas naratora
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) za QR kod sobe

Narator telefon čuva stanje igre i svakom igraču šalje samo ono što on sme da vidi.

## Pokretanje

Ne treba ništa da se instalira. Sajt mora da bude otvoren preko `https://` linka (ne kao lokalni fajl), na primer preko **GitHub Pages**:

1. Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save
2. Za minut-dva sajt je na `https://TVOJ-USERNAME.github.io/mafija/`

Za lokalno testiranje:

```bash
npx serve .
```

## Saveti

- Najpouzdanije je kad su svi telefoni na **istom WiFi-ju**
- Ekran narator telefona treba da ostane upaljen tokom igre
- Pre igre pritisni **Probaj glas** i izaberi glas koji najbolje zvuči
