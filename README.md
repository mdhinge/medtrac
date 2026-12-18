# HomeMed Tracker — Smart Family Medicine Kit

A lightweight, mobile-friendly web app for tracking your household's medicines, expiry dates, stock levels, and storage locations—with optional **real-time family sync** via Firebase and **AI-powered helpers** via Gemini.

---

## Features at a Glance

* **Live Expiry & Stock Dashboard:** Instantly see **Total Medicines**, **Expiring Soon** (within 60 days), **Expired**, and **Low Stock** counts.
* **Search & Filter:** Search by medicine name, active ingredient, usage notes, or storage location, and filter by category.
* **Quick Quantity Updates:** Use the **`−`** and **`+`** buttons on any card to adjust stock right away.
* **Real-Time Family Sync (Firebase):** Every add, edit, or delete syncs automatically across all family devices.
* **Manual Backups:** Export/Import `.json` backup files or copy backup text for WhatsApp/Notes anytime.
* **AI Auto-Fill & Ask AI Assistant (Optional):** Use your own free Gemini API key (stored strictly on each device) to auto-fill medicine details or ask questions about your kit.

---

## How to Use the App

### 1. Add a Medicine
1. Tap **Add Med** in the top-right corner.
2. Enter the **Medicine Name** (e.g., *Pantotas-40* or *Paracetamol*).
3. *(Optional)* Tap **AI Auto-Fill** to automatically populate the active ingredient, category, form, and usage notes.
4. Fill in **Quantity**, **Unit**, **Low Alert** threshold, **Expiry Date**, and **Storage Location**.
5. Tap **Save Medicine**.

### 2. Edit, Restock, or Delete
* **Adjust quantity:** Tap **`−`** or **`+`** directly on the medicine card.
* **Edit details:** Tap **Edit** on a card to update any field.
* **Delete:** Tap **Delete** on a card and confirm in the popup.

### 3. Understanding Status Badges
* **Good (Green):** Safe to use and more than 60 days from expiry.
* **Expiring Soon (Amber):** Expires within the next **60 days**.
* **Expired (Red):** Past its expiry date—do not use.
* **Low Stock (Purple):** Quantity is at or below your chosen **Low Alert** threshold.

---

## Family Sync & Backups

Tap the **Sync** button in the top bar to open **Family Sync & Backup**:

* **Green Sync Icon (`Live Connected`):** Firebase is connected. Every change syncs automatically across all family phones and computers—no manual syncing needed.
* **Sync Local Medicines to Cloud:** A one-time helper button to upload any medicines stored locally on your device to Firebase.
* **Export / Import / Copy Backup Text:** Download a `.json` backup file, restore from one, or copy your list as text to share via WhatsApp or Notes.

---

## Enabling AI Features (Optional)

To keep your API key private, it is **never** stored on GitHub or Firebase—it stays strictly in each device's own browser (`localStorage`).

1. Create a free key at **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)**.
2. In **HomeMed Tracker**, tap **Sync**.
3. Scroll to **Gemini AI API Key (This Device Only)**, paste your `AIzaSy...` key, and tap **Save**.
4. Repeat on each family member's device if they want to use **AI Auto-Fill** or **Ask AI Assistant**.

---

## Installing on Your Phone (App-Like Experience)
* **iPhone (Safari):** Open the app link → tap **Share** → **Add to Home Screen**.
* **Android (Chrome):** Open the app link → tap **`⋮`** → **Add to Home screen** / **Install app**.

---

## Project Files
* `index.html` — The complete HomeMed Tracker application.
* `config.js` — Your separate Firebase configuration file (keep untouched when updating `index.html`).

---

## Medical Disclaimer
HomeMed Tracker and its AI suggestions are for quick household reference only and do **not** replace professional medical advice from a doctor or pharmacist. Always check the medicine packaging and consult a healthcare professional before use.