# Lesson 19: Bargaining Theory, Ultimatum Game, Rubinstein Alternating Offers ও Nash Bargaining — ন্যায্য ভাগ কীভাবে নির্ধারিত হয় এবং ধৈর্য (Patience) কেন দরকষাকষির সবচেয়ে বড় অস্ত্র?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে দুটি পক্ষ যখন একটি সীমিত সম্পদ বা লাভ ভাগ করে (`Bargaining`), তখন কেন মানুষ অন্যায্য অফার দেখলে নিজের লোকসান করেও প্রত্যাখ্যান করে (`Ultimatum Game`), কেন ধৈর্য (`Patience`) ও শক্তিশালী বিকল্প (`BATNA`) তোমাকে সিংহভাগ পাইয়ে দেয়, এবং কীভাবে `Nash Bargaining` দিয়ে সেরা `Win-Win` চুক্তি করা যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-05-Game-Theory-and-World` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৬০ মিনিট Bargaining Simulation` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 01: Incentives ও Nash Equilibrium](../01-game-theory-fundamentals/lesson-01-incentives-payoff-matrix-nash-equilibrium.md), [Lesson 05: BATNA ও Win-Win Negotiation](../05-negotiation-and-batna/lesson-05-batna-win-win-negotiation-and-auctions.md), [Lesson 18: Public Goods ও Quadratic Funding](../18-public-goods-free-rider-problem-and-quadratic-funding/lesson-18-public-goods-free-rider-problem-and-quadratic-funding.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-04-Faith-Ethics-Character`, `Part-15-Microeconomics-and-Business` |
| **Audio / Visual লিংক** | [Lesson 19 অডিও স্ক্রিপ্ট (Plain-Text বাংলা)](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো, আমি তোমার হাতে `100` টাকা দিয়ে বললাম — "এই টাকাটা তুমি আর তোমার পাশের মানুষটা ভাগ করে নাও। তবে নিয়ম একটাই: তুমি শুধু একবার প্রস্তাব দিতে পারবে, যেমন তুমি `90` টাকা রাখবে আর ওকে `10` টাকা দেবে। ও যদি রাজি হয়, দুজনেই টাকা পাবে। আর ও যদি না বলে, তাহলে **কেউ ১ টাকাও পাবে না!**" এখন বলো, তুমি কত টাকা অফার করবে?
* **প্রচলিত ভুল ধারণা (Common Myth):** পুরনো অর্থনীতির বইয়ের "সম্পূর্ণ যুক্তিবাদী রোবট (`Homo Economicus`)" ভাববে — "আমি `99` টাকা রাখব আর ওকে `1` টাকা দেব! কারণ `0` টাকার চেয়ে `1` টাকা তো ভালো, ও নিশ্চয়ই রাজি হবে!" কিন্তু পৃথিবীর প্রায় সব দেশে হাজার হাজার মানুষের ওপর এই **Ultimatum Game** চালিয়ে দেখা গেছে, `20–30` টাকার কম অফার করলে বেশিরভাগ মানুষ রেগে গিয়ে **প্রত্যাখ্যান করে** এবং নিজেও শূন্য পায়! কারণ মানুষ শুধু টাকা নয়, **ন্যায্যতা (`Fairness`) ও সম্মান**কেও গুরুত্ব দেয়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো, গরম রোদের দুপুরে দুই ভাইয়ের সামনে একটি বিশাল আইসক্রিম রাখা আছে। বড় ভাই বলছে, "আইসক্রিমটা ভাগ করে খাই, আমি চার ভাগের তিন ভাগ নেব, তুই এক ভাগ নে।" ছোট ভাই রাজি হচ্ছে না। ওদিকে রোদের তাপে প্রতি মিনিটে আইসক্রিমটা গলে ছোট হয়ে যাচ্ছে! এবার ভাবো, যদি বড় ভাইয়ের খুব তাড়া থাকে (তাকে ৫ মিনিট পর স্কুলে যেতে হবে), আর ছোট ভাইয়ের কোনো তাড়া না থাকে, তাহলে কে বেশি ভাগ পাবে? যে বেশি অপেক্ষা করতে পারবে! কারণ যার **তাড়া বেশি**, আইসক্রিম গলে যাওয়ার ভয়ে সেই আগে ছাড় দিতে বাধ্য হয়। গেম থিওরিতে এর নাম **Rubinstein Bargaining**!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি যদি বন্ধুর সাথে একটা চকলেট ভাগ করো, আর সবসময় বড় টুকরোটা নিজে নিয়ে ওকে একদম ছোট্ট একটা টুকরো দাও, তাহলে ও কি খুশি হয়ে খেলবে? না! ও হয়তো রেগে গিয়ে চকলেটটাই ফেলে দেবে। কিন্তু তুমি যদি বলো — 'একজন ভাগ করুক, আর অন্যজন আগে পছন্দ করে নিক' — দেখবে একদম সমান ও ন্যায্য ভাগ হয়ে গেছে!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Ultimatum Game ও Fairness Penalty):** এককালীন দরকষাকষিতে মানুষ কেবল নিরপেক্ষ লাভ দেখে না, বরং আপেক্ষিক ন্যায্যতা দেখে। অতিরিক্ত লোভ করে অন্য পক্ষকে অপমানজনক অফার দিলে পুরো চুক্তিই ভেঙে যায় (`Zero Payoff`)।
2. **মৌলিক নিয়ম ২ (Rubinstein Alternating Offers — ধৈর্যের গাণিতিক শক্তি):** বাস্তব জীবনে এক কথায় খেলা শেষ হয় না; পালাক্রমে অফার ও কাউন্টার-অফার চলে, আর প্রতি রাউন্ডে সময় নষ্ট হয়ে "পাই (`Pie`)" ছোট হতে থাকে (যেমন দোকানের ভাড়া গুনতে হচ্ছে, বা ফসল নষ্ট হচ্ছে)। যে পক্ষের ধৈর্য (`Discount Factor`, $\delta$) বেশি, সে প্রতিপক্ষকে অপেক্ষায় রেখে বড় অংশ আদায় করে নিতে পারে।
3. **মৌলিক নিয়ম ৩ (Nash Bargaining Solution — Disagreement Point বা BATNA):** নোবেলজয়ী গণিতবিদ John Nash প্রমাণ করেন, দুটি যুক্তিবাদী পক্ষের মধ্যে সেরা ন্যায্য ভাগ নির্ধারিত হয় তাদের **চুক্তি না হলে প্রত্যেকে কতটুকু পাবে (`Disagreement Point`, $d_1, d_2$)** তার ওপর ভিত্তি করে। চুক্তি থেকে যে অতিরিক্ত লাভ (`Surplus`) তৈরি হয়, তা দুজনের মধ্যে সমানভাবে ভাগ হয়!

```mermaid
flowchart LR
    A["মোট লাভ / Pie (P)"] --> B["দুজনের Disagreement Point / BATNA (d1, d2)"]
    B --> C["অতিরিক্ত লাভ বা Surplus = P - d1 - d2"]
    C --> D["ধৈর্য (delta) ও Fairness-এর লড়াই"]
    D -->|"লোভী / অন্যায্য অফার"| E["চুক্তি ভঙ্গ (দুজনেরই ক্ষতি)"]
    D -->|"Nash Bargaining সমাধান"| F["স্থায়ী Win-Win চুক্তি"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  1. **Rubinstein Alternating-Offers Equilibrium (অসীম রাউন্ডে প্রথম প্রস্তাবকারীর অংশ):**
     $$x_1^* = \frac{1 - \delta_2}{1 - \delta_1 \delta_2} \cdot P, \qquad x_2^* = P - x_1^*$$
     এখানে $\delta_1, \delta_2 \in (0, 1)$ হলো দুই পক্ষের ধৈর্যের সূচক (`Discount Factor`)। খেয়াল করো: যদি $\delta_2$ কমে যায় (অর্থাৎ প্রতিপক্ষ অধৈর্য হয়), তবে $1 - \delta_2$ বড় হয় এবং তোমার ভাগ $x_1^*$ বেড়ে যায়!
  2. **Nash Bargaining Solution (সর্বোত্তম Win-Win ভাগ):**
     $$\max_{x_1 + x_2 = P} \; (x_1 - d_1)(x_2 - d_2)$$
     সমাধান করলে পাওয়া যায়:
     $$x_1^* = d_1 + \frac{P - d_1 - d_2}{2}, \qquad x_2^* = d_2 + \frac{P - d_1 - d_2}{2}$$

* **তিনটি Bargaining মডেলের তুলনামূলক টেবিল:**

| মডেল | খেলার ধরন | মূল চালিকাশক্তি | বাস্তব জীবনের উদাহরণ |
| :--- | :--- | :--- | :--- |
| **Ultimatum Game** | এককালীন "Take-it-or-Leave-it" | ন্যায্যতার অনুভূতি (`Fairness`) ও সম্মান | চূড়ান্ত চাকরির অফার, ফিক্সড-প্রাইস চুক্তি |
| **Rubinstein Game** | পালাক্রমে অফার, সময়ের সাথে পাই ছোট হয় | ধৈর্য (`Patience`, $\delta$) ও `First-Mover Advantage` | বাড়ি বা জমি কেনাবেচা, বেতন আলোচনা, ট্রেড ডিল |
| **Nash Bargaining** | সহযোগিতামূলক (`Cooperative`) সমাধান | শক্তিশালী বিকল্প (`BATNA` / $d_1, d_2$) | দুটি কোম্পানির পার্টনারশিপ, কো-ফাউন্ডার ইকুইটি ভাগ |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন):**

```python
# Bargaining Theory Simulation:
# 1) Ultimatum Game (Homo Economicus vs Human Fairness Threshold)
# 2) Rubinstein Alternating-Offers Game (Effect of Patience / Discount Factor)
# 3) Nash Bargaining Solution (Effect of BATNA / Disagreement Points)

pie = 100.0

print("=== 1. Ultimatum Game (Pie = 100 BDT) ===")
for offer in [10, 20, 35, 50]:
    human_accepts = offer >= 30
    status = "ACCEPTED (Win-Win)" if human_accepts else "REJECTED (Both get 0!)"
    print(f"Proposer offers {offer:2d} BDT | Human Responder -> {status}")

print("\n=== 2. Rubinstein Alternating Offers (Patience = Discount Factor delta) ===")
scenarios = [
    ("Equal Patience", 0.90, 0.90),
    ("Player 1 More Patient", 0.95, 0.70),
    ("Player 2 More Patient", 0.70, 0.95),
]
for label, d1, d2 in scenarios:
    p1_share = pie * (1.0 - d2) / (1.0 - d1 * d2)
    p2_share = pie - p1_share
    print(f"{label:22s} (d1={d1:.2f}, d2={d2:.2f}) -> P1 gets {p1_share:5.1f} | P2 gets {p2_share:5.1f}")

print("\n=== 3. Nash Bargaining Solution: max (x - d1)*(pie - x - d2) ===")
for label, d1, d2 in [("Symmetric BATNA (10, 10)", 10, 10), ("Strong P1 BATNA (40, 10)", 40, 10)]:
    best_x = max(range(d1 + 1, int(pie - d2)), key=lambda x: (x - d1) * (pie - x - d2))
    print(f"{label:26s} -> Optimal Split: P1={best_x:.1f}, P2={pie - best_x:.1f} (Surplus split equally)")
```

* **যাচাইকৃত আউটপুট (`Verified Output`):**

```text
=== 1. Ultimatum Game (Pie = 100 BDT) ===
Proposer offers 10 BDT | Human Responder -> REJECTED (Both get 0!)
Proposer offers 20 BDT | Human Responder -> REJECTED (Both get 0!)
Proposer offers 35 BDT | Human Responder -> ACCEPTED (Win-Win)
Proposer offers 50 BDT | Human Responder -> ACCEPTED (Win-Win)

=== 2. Rubinstein Alternating Offers (Patience = Discount Factor delta) ===
Equal Patience         (d1=0.90, d2=0.90) -> P1 gets  52.6 | P2 gets  47.4
Player 1 More Patient  (d1=0.95, d2=0.70) -> P1 gets  89.6 | P2 gets  10.4
Player 2 More Patient  (d1=0.70, d2=0.95) -> P1 gets  14.9 | P2 gets  85.1

=== 3. Nash Bargaining Solution: max (x - d1)*(pie - x - d2) ===
Symmetric BATNA (10, 10)   -> Optimal Split: P1=50.0, P2=50.0 (Surplus split equally)
Strong P1 BATNA (40, 10)   -> Optimal Split: P1=65.0, P2=35.0 (Surplus split equally)
```

* **ফলাফল বিশ্লেষণ:** Rubinstein মডেলে দেখো — যখন দুজনের ধৈর্য সমান (`0.90` বনাম `0.90`), তখন প্রথম প্রস্তাবকারী পায় `52.6` আর দ্বিতীয়জন `47.4`। কিন্তু যেই মুহূর্তে প্লেয়ার ১ বেশি ধৈর্যশীল (`0.95`) আর প্লেয়ার ২ তাড়াহুড়ো করে (`0.70`), তখন প্লেয়ার ১-এর ভাগ লাফ দিয়ে **`89.6`** টাকায় উঠে যায়! আর Nash Bargaining-এ `BATNA` `10` থেকে বাড়িয়ে `40` করতেই প্লেয়ার ১-এর ন্যায্য ভাগ `50` থেকে বেড়ে `65` হয়ে যায়।

* **Edge Cases ও Failure Modes:**
  1. **Asymmetric Information (গোপন BATNA):** বাস্তবে তুমি জানো না প্রতিপক্ষের আসল ধৈর্য ($\delta$) বা বিকল্প ($d_2$) কত। ভুল অনুমান করলে অপ্রয়োজনীয় ধর্মঘট (`Strike`), মামলা বা চুক্তি ভঙ্গ হতে পারে।
  2. **Winner's Bitterness (জিতেও সম্পর্ক নষ্ট):** তুমি হয়তো প্রতিপক্ষের বিপদ বা তাড়াহুড়োর সুযোগ নিয়ে `90/10` চুক্তি করে জিতে গেলে, কিন্তু ভবিষ্যতে সেই মানুষটা আর কখনো তোমার সাথে কাজ করবে না (`Repeated Game Failure`)।
  3. **Deadlock / Ego Trap:** দুজনেই যদি মনে করে "আগে ছাড় দেওয়া মানে হার", তাহলে পুরো আইসক্রিমটাই গলে শূন্য হয়ে যায়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ক্রেতা-বিক্রেতা, চাকরিদাতা-কর্মী, বা দুই দেশের বাণিজ্য প্রতিনিধিরা প্রত্যেকেই নিজের অংশ বাড়াতে চায় কিন্তু চুক্তি ভেঙে শূন্য পেতে চায় না। |
| **Dominant Strategy** | আলোচনার টেবিলে বসার আগেই নিজের `BATNA` শক্তিশালী করা, তাড়াহুড়ো না দেখানো (`High delta`), এবং প্রতিপক্ষকে সম্মানজনক ন্যায্য ভাগ দেওয়া। |
| **Red-Ocean / Exploitation Trap** | শেষ মুহূর্তে চাপে পড়ে (যেমন হাতে টাকা না থাকায় বা জরুরি ডেডলাইনে) দরকষাকষি করতে বসা — এতে তোমার $\delta$ কমে যায় এবং তুমি ঠকে যাও। |
| **Second-Order Effects** | ন্যায্য `Nash Bargaining` চর্চা করলে বাজারে দীর্ঘমেয়াদী পার্টনারশিপ ও উচ্চ-আস্থার (`High-Trust`) ইকোসিস্টেম তৈরি হয়। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে ক্রয়-বিক্রয় ও চুক্তির মূল ভিত্তি হলো *"আন তারাদিন মিনকুম"* — অর্থাৎ উভয় পক্ষের আন্তরিক সন্তুষ্টি। কারও বিপদ বা অসহায়ত্বের সুযোগ নিয়ে (`ইযতিরার` / Distress Exploitation) অন্যায্যভাবে ঠকানো নৈতিকভাবে গর্হিত।
* **নৈতিক সীমারেখা (Red Lines):** ধৈর্য (`Patience`) ও শক্তিশালী বিকল্প (`BATNA`) ব্যবহার করে নিজেকে ঠকার হাত থেকে বাঁচানো বুদ্ধিমত্তা; কিন্তু কোনো অসহায় কৃষক বা বিপদগ্রস্ত মানুষের তাড়াহুড়োর সুযোগ নিয়ে পানির দরে তার সম্পদ কিনে নেওয়া জুলুম।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো ব্যবসায়িক চুক্তি বা পার্টনারশিপ করি, তখন কি আমি শুধু "আমি কতটা নিংড়ে নিতে পারলাম" ভাবি, নাকি "চুক্তি শেষে অন্য পক্ষও যেন খুশি মনে আমার জন্য দোয়া করে" সেটাও ভাবি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ (`ESP` ও Peer-to-Peer স্মার্ট সোলার গ্রিড):** ভাবো, গ্রামের দুই প্রতিবেশীর ছাদে সোলার প্যানেল আছে — একজনের ব্যাটারি ফুল (অতিরিক্ত বিদ্যুৎ আছে), অন্যজনের মেঘলা দিনে বিদ্যুৎ দরকার। দুটি বাড়ির `ESP` কন্ট্রোলার একে অপরের সাথে Wi-Fi বা LoRa দিয়ে কথা বলে প্রতি ৫ মিনিটে স্বয়ংক্রিয়ভাবে **Nash Bargaining** সমীকরণ চালিয়ে এমন একটি ন্যায্য ইউনিট-মূল্য ঠিক করবে, যা গ্রিডের দামের চেয়ে ক্রেতার জন্য কম এবং বিক্রেতার জন্য বেশি লাভজনক!
* **"What If?" চ্যালেঞ্জ:** "আমি ভাগ করব, তুমি আগে বেছে নেবে (`I Cut, You Choose`)" — এই সহজ কৌশলটি ২ জনের বদলে ৩ জন মানুষের মধ্যে জমি বা কেক ভাগ করার ক্ষেত্রে কীভাবে কাজ করবে? নিজের মাথা খাটিয়ে বের করো!

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   - **Shrinking Pie খেলা:** বাড়ির ভাই-বোন বা বন্ধুর সাথে ১০টি বিস্কুট (বা ১০টি কাগজের টুকরো) নিয়ে খেলাটি খেলো। প্রথম রাউন্ডে তুমি অফার করবে। ও রাজি না হলে ২টি বিস্কুট সরিয়ে ফেলা হবে (আইসক্রিম গলে গেল!), পরের রাউন্ডে ও অফার করবে। দেখো, দুজনেই তাড়াতাড়ি ন্যায্য ভাগে (`5-5` বা `6-4`) পৌঁছায় কি না!
   - **Feynman Test:** একজন ব্যবসায়ীকে সহজ বাংলায় বোঝাও কেন "তাড়াহুড়ো করে কিনতে গেলে দাম বেশি পড়ে" (Rubinstein-এর $\delta$) এবং কেন "পকেটে আরেকটা ভালো অপশন থাকলে (`BATNA`) ভালো ডিল পাওয়া যায়।"
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডটি পরিবর্তন করে এমন একটি **Automated Freelancer-Client Negotiator** বানাও, যেখানে ক্লায়েন্টের সর্বোচ্চ বাজেট, ফ্রিল্যান্সারের সর্বনিম্ন খরচ (`d1, d2`) এবং দুজনের ধৈর্য (`delta_1, delta_2`) ইনপুট দিলে কোডটি দেখাবে কত টাকায় চুক্তি হওয়া সবচেয়ে যৌক্তিক।
3. **PhD+ (Research & Invention):** ৩-পক্ষের (`Multi-Party`) কো-ফাউন্ডার ইকুইটি বণ্টনের জন্য `Shapley Value` এবং `Nash Bargaining`-এর মধ্যে তুলনামূলক বিশ্লেষণ করো এবং একটি `ESP` মাইক্রো-গ্রিড প্রাইসিং প্রোটোকলের সিমুলেশন ডিজাইন করো।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

1. **`Ultimatum Game`-এ মানুষ কেন `100` টাকার মধ্যে `10` টাকা অফার পেলে প্রত্যাখ্যান করে `0` টাকা মেনে নেয়?**
   <details>
   <summary>উত্তর দেখো</summary>
   কারণ মানুষ শুধু নিরপেক্ষ টাকার অঙ্ক দেখে না; অন্যায্য ও অপমানজনক আচরণকে শাস্তি দেওয়ার (Fairness Enforcement) মানসিকতা মানুষের মধ্যে গভীরভাবে কাজ করে।
   </details>
2. **`Rubinstein Alternating Offers` মডেলে কোন জিনিসটি দরকষাকষির ক্ষমতা সবচেয়ে বেশি বাড়ায়?**
   <details>
   <summary>উত্তর দেখো</summary>
   ধৈর্য বা Discount Factor (delta)। যার অপেক্ষা করার ক্ষমতা বেশি এবং তাড়াহুড়ো কম, সে প্রতিপক্ষের তুলনায় অনেক বড় অংশ আদায় করতে পারে।
   </details>
3. **`Nash Bargaining Solution` অনুযায়ী চুক্তির অতিরিক্ত লাভ (`Surplus`) কীভাবে ভাগ হয়?**
   <details>
   <summary>উত্তর দেখো</summary>
   প্রথমে দুই পক্ষ তাদের নিজ নিজ Disagreement Point বা BATNA (d1 ও d2) নিশ্চিত করে, এবং বাকি অতিরিক্ত লাভ (P - d1 - d2) উভয়ের মধ্যে সমানভাবে ভাগ হয়ে যায়।
   </details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (`Ultimatum Game`, `Rubinstein Patience` ও `Nash Bargaining` সহজ ভাষায় বোঝাতে পারি)।
- [ ] Python সিমুলেশন চালিয়ে ধৈর্য ($\delta$) ও `BATNA`-র গাণিতিক প্রভাব যাচাই করেছি।
- [ ] নৈতিক সীমারেখা বুঝেছি (নিজেকে রক্ষা করব, কিন্তু অন্যের বিপদের সুযোগ নেব না)।
- [ ] **৳০ Shrinking Pie হোম এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Public Goods, Free-Rider ও Quadratic Funding](../18-public-goods-free-rider-problem-and-quadratic-funding/lesson-18-public-goods-free-rider-problem-and-quadratic-funding.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
