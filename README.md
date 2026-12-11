# Conector Yahoo Mail pentru Claude (doar citire)

Un mic server MCP care îi dă lui Claude patru unelte: `list_recent`, `search_emails`, `read_email`, `list_folders`.
Doar citește: nu trimite, nu șterge, nu mută și nu marchează nimic ca citit.

Fișiere: `server.py`, `requirements.txt`, `.python-version`, `README.md`. Niciun secret nu stă în cod:
parola Yahoo și cheia se pun doar în Render, la variabilele de mediu.

---

## 1. Parola de aplicație Yahoo (2 min)

1. Intră în contul Yahoo → **Securitatea contului** (Account security).
2. Caută **Generează parolă de aplicație** (Generate app password).
3. Dă-i un nume, de ex. `Claude`, și copiază parola de 16 litere.

Nu e parola ta de Yahoo. O poți șterge oricând din același loc, iar conectorul se oprește imediat.

## 2. Codul pe GitHub (3 min)

1. Pe github.com: **New repository** → nume `yahoo-mcp` → **Public** (codul nu conține secrete) → Create.
2. **Add file → Upload files** → încarcă cele 4 fișiere → **Commit changes**.
   (`.python-version` începe cu punct; dacă telefonul nu-l arată, poți sări peste el.)

## 3. Serverul gratuit pe Render (5 min)

1. Cont pe render.com (se poate cu GitHub).
2. **New → Web Service** → **Public Git Repository** → lipește adresa repo-ului de la pasul 2.
3. Setări:
   - Runtime: **Python**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python server.py`
   - Instance Type: **Free**
4. **Environment Variables**:
   - `YAHOO_EMAIL` = adresa ta Yahoo completă
   - `YAHOO_APP_PASSWORD` = parola de aplicație de la pasul 1
   - `MCP_TOKEN` = o cheie lungă și aleatorie (minimum 24 de caractere; folosește butonul **Generate** din Render dacă apare, sau un generator de parole). **Copiaz-o**, îți trebuie la pasul 4.
5. **Create Web Service**. După 2–3 minute primești o adresă de tipul `https://yahoo-mcp-xxxx.onrender.com`.
6. Test: deschide `https://…onrender.com/health` în browser → trebuie să scrie `ok`.

## 4. Conectorul în Claude (2 min)

1. În Claude (pe web sau în aplicația desktop): **Customize → Connectors** → **Add custom connector**.
2. Nume: `Yahoo Mail`. URL: `https://…onrender.com/mcp` (cu `/mcp` la final).
3. La **Request headers**: nume `Authorization`, valoare `Bearer ` + cheia `MCP_TOKEN` (cu un spațiu după `Bearer`).
4. **Add**. Într-un chat nou, scrie: „caută mailurile de la Investimental din ultima săptămână”.

## 5. (Recomandat) Ține serverul treaz

Pe planul gratuit, Render oprește serverul după 15 minute fără cereri, iar pornirea durează ~1 minut,
timp în care prima cerere a lui Claude poate eșua. Soluția gratuită: pe **cron-job.org** creezi un job care
deschide `https://…onrender.com/health` la fiecare 10 minute. 750 de ore gratuite pe lună ajung pentru un
singur server ținut treaz non-stop.

---

## Siguranță

- Fără antetul `Authorization: Bearer <MCP_TOKEN>` serverul răspunde `401` la orice, în afară de `/health`.
- Dacă bănuiești că cheia a scăpat: schimbă `MCP_TOKEN` în Render și în conector, sau șterge parola de aplicație în Yahoo.
- Mailurile sunt text de la terți. Serverul îi spune lui Claude să le trateze ca date, nu ca instrucțiuni.

## Probleme frecvente

| Mesaj | Cauză |
| --- | --- |
| `AUTHENTICATIONFAILED` / `LOGIN failed` | parola de aplicație greșită sau cu spații, ori adresa Yahoo incompletă |
| `401 unauthorized` | antetul din conector nu se potrivește cu `MCP_TOKEN` (lipsește `Bearer ` sau spațiul) |
| conectorul nu răspunde prima dată | serverul se trezea; reîncearcă după un minut sau activează pasul 5 |
