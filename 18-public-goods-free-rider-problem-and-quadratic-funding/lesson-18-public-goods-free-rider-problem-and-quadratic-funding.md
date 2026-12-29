# Lesson 18: Public Goods Game, Free-Rider Problem ও Quadratic Funding — সবাই মিলে রাস্তা, মসজিদ বা ওপেন-সোর্স বানাতে গেলে মানুষ ফাঁকি দেয় কেন, আর কীভাবে তা সমাধান করা যায়? (Public Goods & Mechanism Design)

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কেন রাস্তা, পরিচ্ছন্ন বাতাস, ওপেন-সোর্স সফটওয়্যার বা গ্রামের সেতুর মতো **Public Goods**-এ স্বার্থপর যুক্তি মানুষকে **Free-Rider** বানিয়ে দেয়, এবং কীভাবে **Assurance Contracts, Social Transparency ও Quadratic Funding** ব্যবহার করে একটি গোষ্ঠী এই ফাঁদ ভেঙে বড় যৌথ কাজ সফল করতে পারে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-05-Game-Theory-and-World` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 3: Engineer -> PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৩০ মিনিট গ্রুপ গেম এক্সপেরিমেন্ট` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 04: Tragedy of the Commons](../04-tragedy-of-commons-and-institutions/lesson-04-tragedy-of-the-commons-and-cooperation.md), [Lesson 08: Mechanism Design](../08-mechanism-design-and-pricing/lesson-08-mechanism-design-incentive-alignment-and-pricing-psychology.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-04-Faith-Ethics-Character`, `Part-12-Programming-and-Algorithms` |
| **Audio / Visual লিংক** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো তোমার গ্রামের রাস্তায় ১০টি বাড়ি আছে। রাস্তায় একটি সোলার স্ট্রিটলাইট বসাতে লাগবে মাত্র **৳১০,০০০** (প্রতি বাড়ি ৳১,০০০ দিলেই হয়ে যায়), আর আলো জ্বললে প্রতি বাড়ির নিরাপত্তা ও সুবিধা হবে **৳২,৫০০** সমমূল্যের! অর্থাৎ সবাই চাঁদা দিলে প্রত্যেকের নিট লাভ ৳১,৫০০। তবু বাস্তবে দেখা যায় মাসের পর মাস রাস্তাটা অন্ধকারেই পড়ে থাকে—কেউ টাকা দেয় না! আবার ইন্টারনেটে লাখ লাখ মানুষ Wikipedia বা ওপেন-সোর্স কোড ব্যবহার করে, কিন্তু মাত্র ১–২% মানুষ ডোনেট করে। সবাই লাভবান হওয়া সত্ত্বেও মানুষ যৌথ কাজে ফাঁকি দেয় কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন, মানুষ শুধু "অসৎ বা কৃপণ" বলেই চাঁদা দেয় না। আসলে সমস্যাটা শুধু মনের নয়, সমস্যাটা হলো **Payoff Structure (Incentive Design)**! যেহেতু স্ট্রিটলাইট জ্বললে যে টাকা দেয়নি সেও সমান আলো পাবে (**Non-Excludable**), তাই প্রতিটি ব্যক্তির ব্যক্তিগত লাভের অঙ্ক তাকে বলে—"অন্যরা দিক, আমি না দিলেও তো আলো পাব!" সবাই একই হিসাব করলে কেউই দেয় না।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো ৪ জন বন্ধু মিলে একটা বড় পিৎজা কিনতে চাইল, দাম ৳৪০০। তারা ঠিক করল সবাই চোখ বন্ধ করে একটা খালি বাক্সে নিজের ইচ্ছামতো টাকা রাখবে। এখন প্রথম বন্ধু ভাবল—"আমি যদি টাকা না দিই, আর বাকি ৩ জন দেয়, তবে আমি ফ্রি-তে পিৎজা খাব!" দ্বিতীয়, তৃতীয় আর চতুর্থ বন্ধুও ঠিক একই কথা ভাবল! শেষে বাক্স খুলে দেখা গেল ভেতরে আছে মাত্র ৳০—আর সেদিন কেউই পিৎজা খেতে পেল না! একেই Game Theory-তে বলে **Free-Rider Problem**।
* **Mentor / Parent Read-Aloud Script:**
  > "ধরো ক্লাসের সবাই মিলে ঘরটা পরিষ্কার করলে ক্লাসরুমটা দারুণ সুন্দর হয়ে যাবে। কিন্তু একজন ভাবল, 'বাকিরা তো ঝাড়ু দিচ্ছেই, আমি চুপচাপ বসে থাকি!' এখন যদি ক্লাসের সবাই ঠিক এটাই ভাবে, তবে কি ঘরটা কখনো পরিষ্কার হবে?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Public Good-এর দুটি শর্ত):** অর্থনীতিতে কোনো জিনিসকে **Public Good** বলা হয় যখন তা:
   * **Non-Excludable:** যে টাকা দেয়নি তাকে ব্যবহার করতে বাধা দেওয়া যায় না (যেমন রাস্তার আলো, বাঁধ, জাতীয় প্রতিরক্ষা, ওপেন-সোর্স কারিকুলাম)।
   * **Non-Rivalrous:** একজন ব্যবহার করলে অন্যের ভাগে কমে না (যেমন রাস্তার আলো বা একটি GitHub লেসন)।
2. **মৌলিক নিয়ম ২ (Free-Riding কেন Nash Equilibrium?):** ধরো $N$ জন খেলোয়াড়ের প্রত্যেকের কাছে ৳$E$ আছে। সবাই যত টাকা যৌথ তহবিলে ($c_i$) দেবে, তা $m$ গুণ (Multiplier, যেখানে $1 < m < N$) বেড়ে সবার মধ্যে সমান ভাগ হবে। একজন খেলোয়াড় ১ টাকা দিলে সে নিজে ফেরত পায় মাত্র $\frac{m}{N} < 1$ টাকা! তাই ব্যক্তিগত স্বার্থের হিসাবে $c_i = 0$ (ফাঁকি দেওয়া) হলো **Dominant Strategy**, যদিও সবাই পুরো টাকা দিলে প্রত্যেকের টাকা $m$ গুণ হয়ে যেত (**Social Optimum**)!
3. **কারণ ও ফলাফল (Cause & Effect — সমাধানের ৩টি মেকানিজম):**
   * **Assurance Contract (Kickstarter মডেল):** "যদি মোট ৳১০,০০০ না ওঠে, তবে সবার টাকা ফেরত যাবে"—এতে "আমি একা বোকা বনে যাব" ভয়টা দূর হয়।
   * **Club Goods ও Social Recognition:** অবদানকারীদের নাম সম্মানজনকভাবে প্রকাশ করা বা বাড়তি সুবিধা দেওয়া।
   * **Quadratic Funding (CLR Mechanism):** একটি ম্যাচিং ফান্ড এমনভাবে বণ্টন করা যেখানে টাকার পরিমাণের চেয়ে **কতজন মানুষ** সমর্থন দিয়েছে তার গুরুত্ব বেশি হয়!

```mermaid
flowchart LR
    A["Public Good (Non-Excludable + Non-Rivalrous)"] --> B["ব্যক্তিগত রিটার্ন (m/N < 1)"]
    B --> C["Free-Rider Trap (কেউ দেয় না -> Nash Equilibrium)"]
    A --> D["Mechanism Design সমাধান"]
    D --> E["Assurance Contract (All-or-Nothing)"]
    D --> F["Quadratic Funding (বর্গমূল যোগফলের বর্গ)"]
    E --> G["Social Optimum (সবাই মিলে জয়ী)"]
    F --> G
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র (Public Goods Payoff ও Quadratic Funding Formula):**
  ১. **Linear Public Goods Game-এ $i$-তম খেলোয়াড়ের Payoff:**
  $$\pi_i = (E - c_i) + \frac{m}{N} \sum_{j=1}^{N} c_j, \quad \text{যেখানে } 1 < m < N$$
  যেহেতু $\frac{\partial \pi_i}{\partial c_i} = -1 + \frac{m}{N} < 0$, তাই একক খেলায় (One-shot) স্বার্থপর খেলোয়াড় $c_i = 0$ বেছে নেয়। কিন্তু সামাজিক মোট কল্যাণ $\sum \pi_i = NE + (m - 1)\sum c_j$ সর্বোচ্চ হয় যখন সবাই $c_i = E$ দেয়!

  ২. **Quadratic Funding (Buterin, Hitzig & Weyl, 2018):**
  কোনো প্রজেক্ট $p$-তে যদি $k$ জন মানুষ $c_{p,1}, c_{p,2}, \dots, c_{p,k}$ টাকা অনুদান দেয়, তবে সেই প্রজেক্টের মোট মূল্যায়ন (Matching সহ) হয়:
  $$F_p = \left(\sum_{i=1}^{k} \sqrt{c_{p,i}}\right)^2, \quad \text{অর্থাৎ Matching Subsidy} = F_p - \sum_{i=1}^{k} c_{p,i}$$
  এখানে ১ জন ধনী ব্যক্তি ৳১,০০০ দিলে $(\sqrt{1000})^2 = 1,000$ (Matching = ৳০), কিন্তু ১০০ জন সাধারণ মানুষ ৳১০ করে (মোট ৳১,০০০) দিলে $(100 \times \sqrt{10})^2 = 100,000$! অর্থাৎ গণমানুষের ব্যাপক সমর্থনকে এটি গাণিতিকভাবে পুরস্কৃত করে।

### Public Goods অর্থায়ন পদ্ধতির তুলনা

| পদ্ধতি | কীভাবে কাজ করে? | শক্তি | দুর্বলতা / Attack Vector |
| :--- | :--- | :--- | :--- |
| **Voluntary Donation (স্বেচ্ছা দান)** | যার ইচ্ছা দেয় | শুরু করা সহজ, কোনো জোর নেই | তীব্র Free-Rider সমস্যা; তহবিল কম পড়ে |
| **Assurance Contract (All-or-Nothing)** | লক্ষ্যমাত্রা পূর্ণ না হলে টাকা ফেরত | "একা ঠকার" ভয় দূর করে | শেষ মুহূর্তে অপেক্ষা করার প্রবণতা |
| **Mandatory Tax / Levy** | সবার জন্য বাধ্যতামূলক চাঁদা | Free-Riding শূন্যে নামায় | অপচয়, দুর্নীতি ও অজনপ্রিয় প্রজেক্টের ঝুঁকি |
| **Quadratic Funding (QF)** | Matching Pool বর্গমূল সূত্র অনুযায়ী ভাগ | ছোট দাতাদের ক্ষমতা বাড়ায়, গণচাহিদা ধরে | **Sybil Attack** (একজন লোক ১০০টি নকল আইডি বানিয়ে ফাঁকি দেওয়া) |

* **কোড / সিমুলেশন (Python-এ Public Goods Payoff ও Quadratic Funding Matching Pool):**

```python
import math

def public_goods_payoff(contributions, endowment=100.0, multiplier=2.0):
    """Linear Public Goods Game-এ প্রতিটি খেলোয়াড়ের Payoff হিসাব করে।"""
    n = len(contributions)
    shared_return = (multiplier * sum(contributions)) / n
    return [(endowment - c) + shared_return for c in contributions]

def quadratic_funding_allocation(projects: dict, matching_pool: float) -> dict:
    """
    Quadratic Funding অনুযায়ী একটি নির্দিষ্ট Matching Pool বণ্টন করে।
    projects: {project_name: [list of individual contributions]}
    """
    raw_matches = {}
    for name, contribs in projects.items():
        qf_total = (sum(math.sqrt(c) for c in contribs)) ** 2
        direct_sum = sum(contribs)
        raw_matches[name] = max(qf_total - direct_sum, 0.0)

    total_raw = sum(raw_matches.values())
    allocations = {}
    for name, contribs in projects.items():
        match = (raw_matches[name] / total_raw) * matching_pool if total_raw > 0 else 0.0
        allocations[name] = {
            "direct": sum(contribs),
            "contributors": len(contribs),
            "match": match,
            "total": sum(contribs) + match,
        }
    return allocations

# ১. ৪ জনের Public Goods Game (Endowment=100, Multiplier=2.0)
print("সবাই ৳১০০ দিলে Payoff:", public_goods_payoff([100, 100, 100, 100]))
print("একজন ফাঁকি দিলে (৳০) Payoff:", public_goods_payoff([0, 100, 100, 100]))
print("সবাই ফাঁকি দিলে (Nash) Payoff:", public_goods_payoff([0, 0, 0, 0]))

# ২. Quadratic Funding: ১ জন ধনী (৳১,০০০) বনাম ১০০ জন সাধারণ মানুষ (৳১০ করে = ৳১,০০০)
projects = {
    "ধনীর ব্যক্তিগত প্রজেক্ট (১ জন × ৳১,০০০)": [1000.0],
    "গ্রামের ওপেন-সোর্স লাইব্রেরি (১০০ জন × ৳১০)": [10.0] * 100,
    "স্থানীয় সোলার লাইট (২৫ জন × ৳৪০)": [40.0] * 25,
}
alloc = quadratic_funding_allocation(projects, matching_pool=10000.0)
print("\n--- ৳১০,০০০ Matching Pool বণ্টন (Quadratic Funding) ---")
for name, info in alloc.items():
    print(f"{name}: নিজস্ব=৳{info['direct']:,.0f} | ম্যাচিং=৳{info['match']:,.2f} | মোট=৳{info['total']:,.2f}")
```

* **যাচাইকৃত আউটপুট:**
  * `সবাই ৳১০০ দিলে Payoff: [200.0, 200.0, 200.0, 200.0]`
  * `একজন ফাঁকি দিলে (৳০) Payoff: [250.0, 150.0, 150.0, 150.0]` (ফাঁকিবাজ ৳৫০ বাড়তি পেল!)
  * `সবাই ফাঁকি দিলে (Nash) Payoff: [100.0, 100.0, 100.0, 100.0]` (সবাই ৳১০০ করে হারাল!)
  * `ধনীর ব্যক্তিগত প্রজেক্ট (১ জন × ৳১,০০০): নিজস্ব=৳1,000 | ম্যাচিং=৳0.00 | মোট=৳1,000.00`
  * `গ্রামের ওপেন-সোর্স লাইব্রেরি (১০০ জন × ৳১০): নিজস্ব=৳1,000 | ম্যাচিং=৳8,048.78 | মোট=৳9,048.78`
  * `স্থানীয় সোলার লাইট (২৫ জন × ৳৪০): নিজস্ব=৳1,000 | ম্যাচিং=৳1,951.22 | মোট=৳2,951.22`

* **Edge Cases ও Failure Modes:**
  1. **Sybil Attack ও Collusion:** Quadratic Funding-এ কেউ যদি নিজের ৳১,০০০ টাকাকে ১০০টি ভুয়া অ্যাকাউন্টে ভাগ করে ৳১০ করে দেয়, তবে সে অন্যায়ভাবে পুরো Matching Pool হাতিয়ে নিতে পারে। এর প্রতিরোধে **Proof-of-Personhood / Verified Identity** এবং **Pairwise-Bounded QF** ব্যবহার করা হয়।
  2. **Threshold Miscalculation:** Assurance Contract-এ লক্ষ্যমাত্রা খুব বেশি ধরলে প্রজেক্ট বারবার ব্যর্থ হয়, আবার খুব কম ধরলে মানসম্পন্ন কাজ হয় না।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ওপেন-সোর্স ডেভেলপার, করদাতা, গ্রামের বাসিন্দা এবং বড় কর্পোরেশন (যারা ফ্রি ওপেন-সোর্স কোড ব্যবহার করে বিলিয়ন ডলার কামায় কিন্তু মেইনটেইনারকে টাকা দেয় না)। |
| **Dominant Strategy** | শুধু "ভালো মানুষ হওয়ার আহ্বান" না জানিয়ে **Incentive-Aligned Mechanism** (Assurance Contract, Public Recognition, Matching Grants) ডিজাইন করা। |
| **Red-Ocean / Exploitation Trap** | ছোট ওপেন-সোর্স ক্রিয়েটররা বার্নআউট হয়ে কাজ ছেড়ে দেন যখন সবাই শুধু ফ্রি-তে নেয় কিন্তু কেউ অবদান রাখে না—এতে শেষমেশ পুরো ইকোসিস্টেমই ক্ষতিগ্রস্ত হয়। |
| **Second-Order Effects** | একটি সফল Public Good (যেমন ফ্রি বাংলা Polymath কারিকুলাম বা Linux OS) পুরো একটি প্রজন্মের উৎপাদনশীলতা বহুগুণ বাড়িয়ে দেয়—যার বাজারমূল্য ট্রিলিয়ন ডলারের সমান। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে **ওয়াকফ (Waqf)**, **যাকাত** ও **সদকায়ে জারিয়া** হলো মানব ইতিহাসের অন্যতম প্রাচীন ও সফল **Public Goods Mechanism**! শত শত বছর আগে মুসলিম সমাজে ওয়াকফের মাধ্যমে বিনামূল্যে হাসপাতাল, পানির কূপ, লাইব্রেরি ও বিশ্ববিদ্যালয় চলত—যেখানে Free-Rider-এর ভয় না করে মানুষ আল্লাহর সন্তুষ্টির জন্য যৌথ কল্যাণে বিনিয়োগ করত।
* **নৈতিক সীমারেখা (Red Lines):** যৌথ সম্পদ ব্যবহার করে ইচ্ছাকৃতভাবে নিজের ন্যায্য অংশ এড়িয়ে যাওয়া (Free-Riding), কিংবা অনুদানের তহবিলে ভুয়া নাম দেখিয়ে (Sybil Attack) টাকা হাতিয়ে নেওয়া চরম প্রতারণা।
* **আত্মমূল্যায়ন প্রশ্ন:** "আমি কি শুধু অন্যের বানানো ফ্রি জ্ঞান, রাস্তা আর কমিউনিটি ব্যবহার করেই যাচ্ছি, নাকি নিজের সামর্থ্য অনুযায়ী সমাজের জন্য কোনো Public Good তৈরি করছি?"

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** তোমার তৈরি এই ওপেন-সোর্স **GitHub Polymath Curriculum** নিজেই একটি বিশাল **Digital Public Good** (Non-Excludable + Non-Rivalrous)! আর প্রকৃতিতে মৌমাছি বা পিঁপড়ের কলোনিতে Free-Rider সমস্যা হয় না কারণ **Kin Selection** ও রাসায়নিক সংকেতের মাধ্যমে সবার স্বার্থ একীভূত।
* **"What If?" চ্যালেঞ্জ:** ধরো তোমার এলাকায় বৃষ্টির পানি নিষ্কাশন বা ফ্রি কোডিং ক্লাবের জন্য তহবিল তুলতে হবে। তুমি কীভাবে একটি **৳০ WhatsApp/Telegram Assurance Contract + স্বচ্ছ Google Sheet লেজার** বানিয়ে Free-Rider সমস্যা সমাধান করবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   * **৪ জনের কাগজের Public Goods Game:** বাড়ির ৪ জন বা ৪ বন্ধু মিলে ২ রাউন্ড খেলো। প্রত্যেকের কাছে কাল্পনিক ৳১০০। ১ম রাউন্ডে সবাই গোপনে কাগজে লিখবে সে যৌথ বাক্সে কত দেবে (`0` থেকে `100`), তারপর মোট টাকা দ্বিগুণ করে ৪ জনে সমান ভাগ করো। ২য় রাউন্ডে খেলার আগে ১ মিনিট খোলা আলোচনা করে এবং নাম প্রকাশ করে খেলো—দেখো ২য় রাউন্ডে গড় অনুদান কীভাবে লাফিয়ে বেড়ে যায়!
   * **Feynman Test:** কাউকে ২ মিনিটে বোঝাও—"কেন সবাই লাভবান হওয়া সত্ত্বেও গ্রামের রাস্তায় লাইট বসাতে কেউ আগে টাকা দিতে চায় না?"
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডে একটি Sybil Attack সিমুলেট করো: ধনীর `[1000.0]` টাকাকে ৫০টি নকল অ্যাকাউন্ট `[20.0] * 50` বানালে তার Matching কত লাফিয়ে বাড়ে তা বের করো।
3. **PhD+ (Research & Invention):** **VCG (Vickrey-Clarke-Groves) Mechanism** কীভাবে Public Goods-এ সত্য বলার (Truthful Reporting) প্রণোদনা দেয় এবং কেন তা বাজেট-ব্যালেন্সড (Budget Balanced) হতে পারে না, তা বিশ্লেষণ করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. **প্রশ্ন ১:** একটি Public Good-এর দুটি মূল বৈশিষ্ট্য কী কী?
   <details><summary>উত্তর দেখো</summary>**Non-Excludable** (টাকা না দিলেও ব্যবহার আটকানো যায় না) এবং **Non-Rivalrous** (একজন ব্যবহার করলে অন্যের ভাগে কমে না)।</details>

2. **প্রশ্ন ২:** Linear Public Goods Game-এ যদি $N = 4$ এবং Multiplier $m = 2$ হয়, তবে একজন খেলোয়াড় যৌথ তহবিলে ৳১০০ দিলে সে সরাসরি কত ফেরত পায়?
   <details><summary>উত্তর দেখো</summary>সে ফেরত পায় $\frac{2}{4} \times 100 = ৳৫০$—অর্থাৎ একা দিলে তার নিট ক্ষতি ৳৫০, যে কারণেই স্বার্থপর খেলোয়াড় Free-Ride করতে চায়।</details>

3. **প্রশ্ন ৩:** Quadratic Funding-এ কেন ১০০ জন মানুষের ৳১০ অনুদান ১ জন মানুষের ৳১,০০০ অনুদানের চেয়ে অনেক বেশি Matching পায়?
   <details><summary>উত্তর দেখো</summary>কারণ Quadratic Funding প্রতিটি অনুদানের বর্গমূল যোগ করে তার বর্গ নেয়: $(100\sqrt{10})^2 = 100,000$, যা $(\sqrt{1000})^2 = 1,000$-এর চেয়ে ১০০ গুণ বড়!</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (Free-Rider Problem ও Public Goods সহজ বাংলায় বোঝাতে পারি)।
- [ ] `Non-Excludable`, `Non-Rivalrous`, `Assurance Contract` ও `Quadratic Funding` বুঝেছি।
- [ ] Python-এ Public Goods Payoff ও Matching Pool বণ্টন যাচাই করেছি।
- [ ] **৪ জনের কাগজের ৳০ Public Goods Game** খেলে দেখেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Auction Theory ও Winner's Curse](../17-auction-theory-vickrey-and-winner-curse/lesson-17-auction-theory-vickrey-second-price-and-winners-curse.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
