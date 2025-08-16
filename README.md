# Rummy AI Pro 🎴

This is an AI helper for Rummy that suggests which card to discard and whether to pick from the discard pile.
It works with **screenshots + OpenCV card detection**.

## 🚀 Features
- Wild Joker support (per-deal)
- Printed Joker handling
- Template-based card detection with OpenCV
- ROI config + auto bottom-strip crop
- Streamlit web app interface

## 🛠️ How to Deploy on Streamlit Cloud

1. Fork or upload this repo to your GitHub account.
2. Go to [Streamlit Cloud](https://share.streamlit.io/).
3. Login with GitHub and click **New App**.
4. Select this repo and set main file to `app.py`.
5. Click Deploy 🚀

Your app will be live at a URL like:
```
https://your-username-rummy-ai-pro.streamlit.app
```

## 🖼️ Templates
Put cropped card templates in `templates/` folder.  
Naming convention: `AH.png, 10S.png, QD.png, JOKER.png`  
- H = Hearts ♥  
- D = Diamonds ♦  
- C = Clubs ♣  
- S = Spades ♠  

