# SmartKirana AI — WhatsApp Business Edition
<img width="1866" height="907" alt="image" src="https://github.com/user-attachments/assets/b223fee5-d8ef-4b91-bc7e-61c6316104ff" />

A complete, modular, VS Code-ready full-stack shop management & WhatsApp Business communication platform.

## Technology Stack
- **Backend:** Python 3.10+, **Pydantic v2** (strict schema validation), **Requests** (Meta WhatsApp Cloud API Graph v21.0 client), Built-in Threaded HTTP REST Server
- **Database:** **SQLite3** (`data/smartkirana.db` — auto-created and seeded on first run)
- **WhatsApp Integration:**
  - **Dual Mode:** Works immediately in **DEMO + `wa.me` Instant Share** mode out of the box, AND supports **Live Meta WhatsApp Cloud API** via `.env`
  - **Automatic Digital Receipts:** Sends formatted bilingual (English + Roman Urdu) receipts when a customer buys items or makes a credit payment
  - **WhatsApp Communication Hub:** Full chat threads for customers & suppliers, 1-click credit reminders, supplier quote requests, promotional broadcasts, and an **Inbound WhatsApp Webhook + AI Auto-Reply** simulator
- **Frontend:** Modular HTML5 / CSS3 / ES6 JavaScript (Dark/Light mode, EN/اردو toggle, `Ctrl+K` Global Search)

## Quick Start in VS Code

1. Unzip `SmartKirana-AI-WhatsApp-v2.zip` and open the `smartkirana-ai-whatsapp` folder in **VS Code** (`File → Open Folder`).
2. Install the two lightweight Python packages in the VS Code Terminal (`Ctrl + `` `):
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the project** by pressing **`F5`** (uses `.vscode/launch.json`) **OR** running:
   ```bash
   python run.py
   ```
4. Open **[http://127.0.0.1:8000](http://127.0.0.1:8000)** in your browser.
   The owner dashboard links to the customer-facing shop at **[http://127.0.0.1:8000/shop](http://127.0.0.1:8000/shop)**.

## Customer Shop, Checkout & Chat
- The shop catalog reads live products and stock from the same SQLite database as the dashboard.
- Checkout reserves stock, creates a website order visible in **Live Orders**, and can send an order receipt to the customer's WhatsApp number.
- Customers can choose **Cash on delivery** or **Pay at shop**. The dashboard can mark a pending order paid after the payment is actually received; credit orders remain in **Credit & Payments**.
- The shop chatbot accepts English and Urdu messages and uses the existing inventory, supplier, credit, seasonal, and order assistant. When a visitor supplies a WhatsApp number, the conversation is saved in **WhatsApp Hub**.
- No online card or wallet gateway is configured. To accept online payments, connect a payment provider and credentials before offering that option.

## Enabling Live Meta WhatsApp Cloud API (Optional)
1. Copy `.env.example` to `.env`.
2. Set `WHATSAPP_MODE=live`, `WHATSAPP_PHONE_NUMBER_ID`, and `WHATSAPP_ACCESS_TOKEN` from your [Meta for Developers](https://developers.facebook.com/) WhatsApp Business app.
3. Point your Meta Webhook URL to `https://<your-domain>/api/whatsapp/webhook` using `WHATSAPP_VERIFY_TOKEN`.

## Running Automated Tests in VS Code
```bash
python -m unittest discover -s tests -v
```
