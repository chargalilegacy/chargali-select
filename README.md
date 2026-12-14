# CHARGALI SELECT | International B2B Trade Platform

ვებ-პლატფორმა **CHARGALI SELECT**-ისთვის (`index.html`) — **Chargali Legacy**-ის საერთაშორისო B2B კომერციული ინიციატივა, რომელიც აკავშირებს ქართული ღვინისა და ალკოჰოლური სასმელების შერჩეულ მწარმოებლებს საერთაშორისო იმპორტიორებთან, დისტრიბუტორებთან და სტრატეგიულ პარტნიორებთან აფრიკის, ახლო აღმოსავლეთისა და აზიის ბაზრებზე.

## ძირითადი სექციები და ფუნქციონალი

* **4-ენოვანი ინტერფეისი და RTL მხარდაჭერა (`EN` / `KA` / `RU` / `AR`):** სრული გადართვა ინგლისურ, ქართულ, რუსულ და არაბულ (`dir="rtl"`) ენებს შორის (`localStorage`-ში შენახვით `chargaliLang`).
* **ჰიდერი და ჰერო (`#home`):** Sticky ნავიგაცია, ენების გადამრთველი, მობილური მენიუ (`#menuToggle`), split hero და B2B სტატუსის პანელი (`01 / WINE`, `02 / BRANDY`, `03 / CHACHA`, `04 / SPIRITS`).
* **პოზიციონირება (`#about`):** ინფორმაცია ქართული პროდუქციის საერთაშორისო სავაჭრო და სადისტრიბუციო შესაძლებლობების შესახებ.
* **პორტფელი (`#portfolio`):** ბარათები **Georgian Premium Wine**, **Georgian Brandy**, **Georgian Chacha** და **Selected Georgian Spirits**.
* **პარტნიორები და ბიზნესმოდელები (`#partners`):** სექციები **International Buyers** და **Georgian Producers**, ასევე 3 თანამშრომლობის მოდელი (**Trade Brokerage**, **Distribution Partnerships**, **Market Representation**).
* **ბაზრები (`#markets`):** რეგიონული მიმართულებები — **Africa**, **Middle East** და **Asia**.
* **Chargali Legacy-ის კავშირი (`#legacy`):** ფშავის რეგიონში სამთო სტუმარმასპინძლობის, ველნესისა და ეკოტურიზმის ხედვა და ბმული `https://chargali-legacy.blogspot.com/?m=1`.
* **6-საათიანი არხის სტატუსი და პოსტები (`#posts`):**
  * `.feed-hub-card`: `Unified Feed Stand-By · 6h Cycle` ბეიჯი, `ბოლო სინქრონიზაცია` / `შემდეგი 6h ციკლი` დროის მაჩვენებელი (12-საათიანი ფორმატით) და `განახლება (6h Sync)` ღილაკი (`#feedSyncBtn`), 6-საათიანი (`6 * 60 * 60 * 1000` ms) ციკლით (`chargaliSelectFeed6h_v1`).
  * `.feed-standby-box`: სტატუსის შეტყობინება დამტკიცებული ჩანაწერების ლოდინის შესახებ (წყაროები: UN Tourism, World Bank, AfDB, UNCTAD, UN, ITC და ოფიციალური ტურიზმის უწყებები; კატეგორიები A/B/C).
  * პოსტების შექმნის ფორმა (`#postForm` — `TRADE UPDATE`, `PORTFOLIO`, `MARKETS`, `CHARGALI LEGACY`), წაშლის ღილაკი და ლოკალური შენახვა `localStorage`-ში (`chargaliSelectPosts`).
* **B2B მოთხოვნის ფორმა (`#contact`):** ფორმა (`#contactForm`), რომელიც აგენერირებს `mailto:chargalilegacy@gmail.com` შეტყობინებას.

## ფაილები და აქტივები

პროექტი განთავსებულია ერთ `index.html` ფაილში და იყენებს გარე სურათებს / GitHub რეპოზიტორიუმის აქტივებს:
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_000000009314821198e896ca8fb5c598.png` — პოზიციონირების სექციის სურათი
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_1797001857751.jpg`, `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/selected-drinks.jpg`, `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_00000000fbf08211aa32ff7757092795.png` — პორტფელის ბარათების სურათები
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_00000000d8e882118a481402ff151cb5.png`, `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/Screenshot_20261201_192622_Gallery.jpg` — ბიზნესქსელის გალერეის სურათები
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_1797002705612.jpg` — Distribution Partnerships ბარათის სურათი
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_00000000aa4482118d789d77d18e50a8.png` — საერთაშორისო ბაზრების ბანერი
* `https://raw.githubusercontent.com/chargalilegacy/chargali-select/main/file_1797002534176.jpg` — კონტაქტის სექციის სურათი

## გაშვება და გამოქვეყნება

1. განათავსეთ `index.html` რეპოზიტორიუმში.
2. გამოაქვეყნეთ **GitHub Pages**-ის საშუალებით (`Settings → Pages → Deploy from a branch`).

## კონტაქტი

* **ელფოსტა:** `chargalilegacy@gmail.com`
* **Chargali Legacy ბლოგი:** `https://chargali-legacy.blogspot.com/?m=1`
