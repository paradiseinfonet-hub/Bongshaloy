# বংশালয় ডিরেক্টরি — GitHub Pages

## প্রথমবার ডিপ্লয়
1. github.com-এ অ্যাকাউন্ট খুলে **New repository** চাপুন (নাম যেমন `banshala`, **Public**)।
2. **Add file → Upload files** থেকে `index.html`, `.nojekyll`, `README.md` আপলোড করে **Commit changes** দিন।
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**।
4. কয়েক মিনিট পর সাইট: `https://USERNAME.github.io/banshala/`

## আগের তথ্য আনা
পুরোনো ফাইলে যোগ করা তথ্য থাকলে সেখান থেকে JSON ব্যাকআপ নিন, নাম দিন `data.json`, রিপোজিটরিতে আপলোড করুন।

## টোকেন তৈরি (একবার)
GitHub **Settings → Developer settings → Fine-grained tokens → Generate new token**
- Repository access: **Only select repositories** → `banshala`
- Permissions → **Contents: Read and write**

টোকেন কাউকে দেবেন না, কোনো ফাইলে লিখবেন না।

## লাইভ আপডেট
অ্যাডমিন লগইন → সেটিংস → **লাইভ সাইট আপডেট** → রিপোজিটরি ও টোকেন দিন → **লাইভে প্রকাশ করুন**।

ডিজাইন বদলালে শুধু নতুন `index.html` আপলোড করুন; `data.json` অক্ষত থাকবে।
