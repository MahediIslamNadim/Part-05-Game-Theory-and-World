# Lesson 15: Matching Markets, Stable Marriage (Gale-Shapley Algorithm) ও Market Design — টাকা ছাড়াও কীভাবে সবচেয়ে ন্যায্য জুটি, স্কুল-কলেজ ভর্তি ও কিডনি এক্সচেঞ্জ কাজ করে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝতে পারবেন যেখানে টাকা দিয়ে কেনাবেচা করা যায় না (যেমন বিশ্ববিদ্যালয়ে ভর্তি, মেডিকেল রেসিডেন্সি বা কিডনি দান), সেখানে কীভাবে **Gale-Shapley Algorithm** ও **Market Design** ব্যবহার করে স্থিতিশীল (`Stable`), প্রতারণামুক্ত (`Strategy-Proof`) এবং ন্যায্য জুটি তৈরি করা হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-05-Game-Theory-and-World` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Polymath / Economist` |
| **আনুমানিক সময়** | ৫০ মিনিট পড়া + ৭৫ মিনিট Build Challenge |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 08: Mechanism Design ও Pricing](../08-mechanism-design-and-pricing/lesson-08-mechanism-design-incentive-alignment-and-pricing-psychology.md), [Lesson 14: Voting Systems ও Arrow's Impossibility](../14-voting-systems-social-choice-and-arrows-impossibility/lesson-14-voting-systems-arrows-impossibility-and-collective-decisions.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-04-Faith-Ethics-Character`, `Part-12-Programming-and-Algorithms` |
| **Audio / Visual লিংক** | [Lesson 15 অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** বাজারে আম কিনতে গেলে দাম বাড়ে-কমে এবং যার টাকা বেশি সে আম কিনে নেয়। কিন্তু বাংলাদেশের সেরা বিশ্ববিদ্যালয়ে ভর্তি, হাসপাতালে ডাক্তার নিয়োগ কিংবা একজন রোগীর জন্য কিডনি দাতা খোঁজার ক্ষেত্রে তো টাকা দিয়ে নিলাম করা যায় না! ধরুন, ৩ জন শিক্ষার্থী ৩টি কলেজে ভর্তি হতে চায়—আবার প্রতিটি কলেজও শিক্ষার্থীদের মেধা অনুযায়ী পছন্দের তালিকা করেছে। কীভাবে সবাইকে এমনভাবে ভাগ করে দেবেন যাতে কোনো শিক্ষার্থী ও কোনো কলেজ মিলে গোপনে "আরে, আমরা দুজন তো নিজেদের বর্তমান জায়গার চেয়ে একে অপরকে বেশি পছন্দ করি, চলো নিয়ম ভেঙে হাত মেলাই!" বলার সুযোগ না পায়?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন, "যে আগে আবেদন করবে তাকে সিট দিয়ে দিলেই তো ঝামেলা শেষ (First-Come, First-Served)!" অথবা "লটারি করলেই সবচেয়ে ন্যায্য হয়।" বাস্তবে, আগে এলে আগে পাবেন বা অগোছালো পছন্দতালিকার কারণে ভালো শিক্ষার্থীরা পছন্দের কলেজ হারায়, আবার কলেজগুলোও ভালো শিক্ষার্থী পায় না—যাকে অর্থনীতিতে **Market Unraveling** এবং **Blocking Pair** বলা হয়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরুন, ক্লাসে ৩ জন ছেলে আর ৩ জন মেয়ে মিলে বিজ্ঞান মেলার প্রজেক্টের জন্য জুটি বাঁধবে। প্রত্যেকের মনে পছন্দের তালিকা আছে—১ নম্বর, ২ নম্বর, ৩ নম্বর। এখন নিয়ম হলো: প্রথমে প্রতিটি ছেলে তার ১ নম্বর পছন্দের মেয়ের কাছে গিয়ে বলবে, "চলো একসাথে প্রজেক্ট করি।" কোনো মেয়ের কাছে যদি ২ জন ছেলে আসে, তবে মেয়েটি তার পছন্দের তালিকায় যে উপরে আছে তাকে বলবে, "তুমি এখন আমার পাশে দাঁড়াও (তবে পাকা কথা নয়!)", আর অন্যজনকে বিনয়ের সাথে না করে দেবে। যে ছেলেটি না শুনল, সে পরের রাউন্ডে তার ২ নম্বর পছন্দের মেয়ের কাছে যাবে। যদি সেই মেয়ের পাশে আগে থেকে অন্য কেউ থাকে, কিন্তু নতুন ছেলেটি তার বেশি পছন্দের হয়, তবে সে নতুনজনকে রাখবে আর আগেরজনকে বিদায় দেবে। এভাবে চলতে থাকলে একসময় সবাই জুটি পেয়ে যাবে—আর কেউ আর দল ভাঙতে চাইবে না! এটাই **Deferred Acceptance** বা নোবেলজয়ী **Gale-Shapley** জাদু।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, স্কুলে টিম বানানোর সময় সবাই যদি শুধু নিজের সবচেয়ে পছন্দের বন্ধুর কাছে দৌড়ায়, তবে বিশৃঙ্খলা হয়? কিন্তু সবাই যদি পালা করে প্রস্তাব দেয় এবং সেরা পছন্দটা না মেলা পর্যন্ত অপেক্ষা করে, তাহলে শেষ পর্যন্ত এমন টিম তৈরি হয় যেখানে কেউ আর বদলাতে চায় না!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

২০১২ সালে এই কাজের জন্য অর্থনীতিতে নোবেল পুরস্কার পান **Lloyd Shapley** এবং **Alvin Roth**। এর পেছনের ৩টি মৌলিক নিয়ম:

1. **মৌলিক নিয়ম ১ — Commodity Market বনাম Matching Market:** সাধারণ বাজারে (চাল, ডাল, ফোন) **দাম (`Price`)** সবকিছু ঠিক করে—আপনি টাকা দিলেই দোকানদার বিক্রি করতে বাধ্য। কিন্তু **Matching Market**-এ (বিশ্ববিদ্যালয় ভর্তি, চাকরি, বিয়ে, কিডনি দান) শুধু আপনার চাইলেই হবে না—অপর পক্ষকেও আপনাকে বেছে নিতে হবে! অর্থাৎ এখানে **দুই পক্ষের পছন্দ (`Two-Sided Preference`)** জরুরি।
2. **মৌলিক নিয়ম ২ — Blocking Pair ও Stability (স্থিতিশীলতা):** ধরুন, রাফি ভর্তি হলো কলেজ-বি-তে, আর কলেজ-এ নিল সাকিবকে। কিন্তু রাফি কলেজ-এ-কে বেশি পছন্দ করে **এবং** কলেজ-এ-ও সাকিবের চেয়ে রাফিকে বেশি পছন্দ করে! তাহলে `(রাফি, কলেজ-এ)` হলো একটি **Blocking Pair**। তারা দুজনেই নিয়ম ভেঙে আলাদাভাবে চুক্তি করে ফেলবে। যে Matching-এ একটিও Blocking Pair থাকে না, তাকে **Stable Matching** বলে।
3. **মৌলিক নিয়ম ৩ — Deferred Acceptance (বিলম্বিত গ্রহণযোগ্যতা):** কোনো পক্ষই সাথে সাথে চূড়ান্ত "হ্যাঁ" বলে না; তারা কেবল "এখন পর্যন্ত পাওয়া সেরা প্রস্তাবটি হাতে ধরে রাখে" (`Tentative Hold`)। এর ফলে নতুন ও ভালো প্রস্তাব এলে আপগ্রেড করার সুযোগ থাকে এবং অ্যালগরিদমটি গাণিতিকভাবে ১০০% নিশ্চিতভাবে একটি Stable ফলাফলে পৌঁছায়।

```mermaid
flowchart LR
    A["মুক্ত আবেদনকারী (Free Proposer)"] --> B["তার তালিকার পরবর্তী সেরা প্রতিষ্ঠানে আবেদন"]
    B --> C{"প্রতিষ্ঠানটি কি খালি?"}
    C -->|"হ্যাঁ"| D["সাময়িকভাবে গ্রহণ (Tentative Match)"]
    C -->|"না (আগে কেউ আছে)"| E{"নতুন আবেদনকারী কি আগেরজনের চেয়ে বেশি পছন্দের?"}
    E -->|"হ্যাঁ"| F["নতুনজনকে রাখা ও আগেরজনকে মুক্ত করা"]
    E -->|"না"| G["নতুন আবেদনকারী প্রত্যাখ্যাত"]
    F --> H{"আর কোনো মুক্ত আবেদনকারী বাকি?"}
    G --> H
    D --> H
    H -->|"হ্যাঁ"| A
    H -->|"না"| I["চূড়ান্ত Stable Matching সম্পন্ন"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **গাণিতিক উপপাদ্য (Gale-Shapley Theorem, 1962):**
  ধরা যাক $M$ (আবেদনকারী) এবং $W$ (প্রতিষ্ঠান) দুটি সমসংখ্যক সেট ($|M| = |W| = n$), এবং প্রত্যেকের একটি পূর্ণাঙ্গ র‍্যাঙ্কিং (`Strict Preference Ordering`) আছে।
  - **অস্তিত্ব (Existence):** প্রতিটি ইনপুটের জন্য অন্তত একটি **Stable Matching** সবসময় বিদ্যমান।
  - **সময় জটিলতা (Time Complexity):** প্রতিটি আবেদনকারী সর্বোচ্চ $n$ বার প্রস্তাব দিতে পারে, তাই অ্যালগরিদমটি সর্বোচ্চ $n^2$ ধাপে শেষ হয়:
    $$T(n) = O(n^2)$$
  - **Proposer-Optimal Property:** যারা প্রস্তাব দেয় (`Proposers`), তারা সমস্ত সম্ভবপর Stable Matching-এর মধ্যে তাদের **সম্ভাব্য সেরা (`Best Valid Partner`)** জুটি পায়; আর যারা প্রস্তাব গ্রহণ করে (`Receivers`), তারা পায় তাদের সম্ভাব্য সর্বনিম্ন বৈধ জুটি!

* **তুলনামূলক বিশ্লেষণ টেবিল (ভিন্ন ভিন্ন Matching পদ্ধতি):**

| পদ্ধতি | Stable (স্থিতিশীল)? | Strategy-Proof (সত্য বলায় লাভ)? | বাস্তব প্রয়োগ |
| :--- | :--- | :--- | :--- |
| **Gale-Shapley (Deferred Acceptance)** | হ্যাঁ (১০০% নিশ্চিত) | প্রস্তাবকারীদের জন্য হ্যাঁ | মেডিকেল রেসিডেন্সি (NRMP), নিউইয়র্ক হাই স্কুল ভর্তি |
| **Boston Mechanism (Immediate Acceptance)** | না (Blocking Pair থাকে) | না (মিথ্যা র‍্যাঙ্কিং দিতে বাধ্য হয়) | পুরোনো স্কুল ভর্তি ব্যবস্থা (পরে বাতিল করা হয়েছে) |
| **Top Trading Cycles (TTC)** | Pareto Efficient (তবে সবসময় Stable নয়) | হ্যাঁ | **Kidney Exchange** (কিডনি বিনিময় চেইন) |

* **কোড / সিমুলেশন (Python-এ Gale-Shapley Algorithm):**

```python
def gale_shapley(students_pref, colleges_pref):
    """
    students_pref: dict {student: [college1, college2, ...]}
    colleges_pref: dict {college: [student1, student2, ...]}
    Returns: dict {college: student} (Stable Matching)
    """
    free_students = list(students_pref.keys())
    next_proposal = {s: 0 for s in students_pref}
    college_match = {}

    # দ্রুত তুলনার জন্য প্রতিটি কলেজের র‍্যাঙ্ক টেবিল তৈরি
    college_rank = {
        c: {s: rank for rank, s in enumerate(prefs)}
        for c, prefs in colleges_pref.items()
    }

    while free_students:
        student = free_students.pop(0)
        college = students_pref[student][next_proposal[student]]
        next_proposal[student] += 1

        if college not in college_match:
            college_match[college] = student
        else:
            current_student = college_match[college]
            if college_rank[college][student] < college_rank[college][current_student]:
                college_match[college] = student
                free_students.append(current_student)
            else:
                free_students.append(student)

    return college_match

students = {
    "Rafi": ["BUET", "DU", "SUST"],
    "Nabila": ["DU", "BUET", "SUST"],
    "Sakib": ["BUET", "SUST", "DU"],
}
colleges = {
    "BUET": ["Nabila", "Rafi", "Sakib"],
    "DU": ["Rafi", "Nabila", "Sakib"],
    "SUST": ["Rafi", "Sakib", "Nabila"],
}

print("Stable Matching (College -> Student):", gale_shapley(students, colleges))
```

* **Edge Cases ও Failure Modes (কখন এটি ভেঙে পড়ে?):**
  1. **Couples Problem (দম্পতি বা জোড়া আবেদনকারী):** মেডিকেল রেসিডেন্সিতে যখন স্বামী-স্ত্রী একই শহরে কাজ চান, তখন তাদের পছন্দ একে অপরের ওপর নির্ভরশীল হয়ে পড়ে; এতে অনেক সময় কোনো Stable Matching-ই না-ও থাকতে পারে!
  2. **Thick Market ও Congestion (অতিরিক্ত ভিড় বা কম অংশগ্রহণকারী):** কিডনি এক্সচেঞ্জ মার্কেটে পর্যাপ্ত দাতা-গ্রহীতা না থাকলে (`Thin Market`) চেইন তৈরি হয় না। আবার খুব বেশি অপশন থাকলে সময়মতো যাচাই করা কঠিন হয়ে পড়ে (`Congestion`)।
  3. **Repugnant Markets (নৈতিকভাবে অগ্রহণযোগ্য বাজার):** কিডনি কেনাবেচা আইনত ও নৈতিকভাবে নিষিদ্ধ। তাই Alvin Roth টাকা ছাড়াই **Kidney Exchange Cycle** (রোগী A-এর দাতা রোগী B-কে, আর রোগী B-এর দাতা রোগী A-কে কিডনি দেবে) ডিজাইন করে হাজার হাজার জীবন বাঁচিয়েছেন।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | শিক্ষার্থী, বিশ্ববিদ্যালয়, চাকরিদাতা ও চাকরিপ্রার্থী—প্রত্যেকেই নিজের সর্বোচ্চ পছন্দটি পেতে চায় এবং অনেক সময় সিস্টেমকে ধোঁকা দিতে (`Gaming the System`) চেষ্টা করে। |
| **Dominant Strategy** | `Deferred Acceptance` সিস্টেমে প্রস্তাবকারীদের (যেমন শিক্ষার্থীদের) জন্য নিজের **আসল পছন্দের তালিকা (`Truthful Reporting`)** জমা দেওয়াই গাণিতিকভাবে Dominant Strategy—মিথ্যা বলে কোনো লাভ হয় না! |
| **Red-Ocean / Exploitation Trap** | পুরোনো `Boston Mechanism`-এ (১ম চয়েস না পেলে ২য় চয়েসও হাতছাড়া হয়ে যাওয়ার ভয়) সাধারণ অভিভাবকরা কৌশল না জানার কারণে ভালো স্কুল হারাতেন, আর ধনী/অভিজ্ঞরা সিস্টেম হ্যাক করে সুবিধা নিতেন। |
| **Second-Order Effects** | `Proposer-Optimal` হওয়ার কারণে সিস্টেম ডিজাইনার যে পক্ষকে "প্রস্তাবকারী" (`Proposer`) বানাবেন, দীর্ঘমেয়াদে সেই পক্ষই বেশি সুবিধা পাবে—তাই মার্কিন মেডিকেল রেসিডেন্সি অ্যালগরিদমটি ১৯৯০-এর দশকে হাসপাতাল-কেন্দ্রিক থেকে পরিবর্তন করে **ডাক্তার-কেন্দ্রিক** করা হয়েছিল। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ন্যায়বিচার (`Adl`) শুধু ব্যক্তিগত সততা দিয়ে হয় না, বরং সমাজে **ন্যায্য সিস্টেম ডিজাইন** করতে হয়। একটি খারাপ সিস্টেম ভালো মানুষকেও মিথ্যা কৌশল নিতে বাধ্য করে, আর একটি সুন্দর ও ন্যায্য সিস্টেম (যেমন `Kidney Exchange` বা স্বচ্ছ ভর্তি পদ্ধতি) অসহায় ও সাধারণ মানুষের অধিকার রক্ষা করে।
* **নৈতিক সীমারেখা (Red Lines):** মানুষের অঙ্গপ্রত্যঙ্গ, শিক্ষা বা ন্যায়বিচারকে নিলামের পণ্য (`Repugnant Market`) বানানো সম্পূর্ণ অনৈতিক ও হারাম। অ্যালগরিদম যেন কখনোই ধনী বা প্রভাবশালীদের গোপন সুবিধা না দেয়, তা নিশ্চিত করা প্রকৌশলীর আমানত।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো টিম, ব্যবসা বা কমিউনিটির নিয়ম তৈরি করি, তখন কি সেই নিয়মটি সৎ ও সাধারণ মানুষের জন্য সহজ, নাকি কেবল চালাক লোকদের সুবিধা দেয়?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **Internet & Cloud Computing (CDN Routing):** Akamai-এর মতো বিশ্বের বৃহত্তম `Content Delivery Network` (CDN) কোটি কোটি ইউজারের রিকোয়েস্টকে পৃথিবীর সেরা সার্ভারের সাথে যুক্ত করতে **Gale-Shapley**-এর মতো Stable Matching অ্যালগরিদম ব্যবহার করে!
  - **Robotics & Multi-Drone Swarms:** আকাশে ২০টি `ESP` ড্রোনকে ২০টি টার্গেট লোকেশনে (যেমন ফসলের মাঠে স্প্রে বা উদ্ধারকাজে) সবচেয়ে কম ব্যাটারি খরচে পাঠাতে `Matching Algorithm` ব্যবহার করা হয়।
* **"What If?" চ্যালেঞ্জ:** বাংলাদেশের সরকারি-বেসরকারি হাসপাতালগুলোতে রক্ত ও অঙ্গদানের (যেমন রক্তের দুর্লভ গ্রুপ বা কিডনি এক্সচেঞ্জ) জন্য যদি একটি সম্পূর্ণ বিনামূল্যের, স্বচ্ছ ও প্রতারণামুক্ত `Matching Market` অ্যাপ তৈরি করেন, তবে কীভাবে সেখানে মানুষ এবং হাসপাতালের আস্থা নিশ্চিত করবেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট — "কাগজের কার্ডে Stable Marriage গেম"):**
   - **খরচ:** ৳০ (শুধু ৬টি কাগজের টুকরো ও কলম)।
   - **পদ্ধতি:** ৩টি কাগজে ৩ জন বন্ধুর নাম (A, B, C) এবং বাকি ৩টিতে ৩টি খেলার নাম (ক্রিকেট, ফুটবল, দাবা) লিখুন। প্রতিটি কার্ডের পেছনে ১, ২, ৩ করে পছন্দের ক্রম লিখে দিন। এবার প্রথমে বন্ধুদেরকে প্রস্তাবকারী বানিয়ে `Gale-Shapley` চালান ও ফলাফল লিখুন। এরপর ঠিক একই পছন্দের তালিকা রেখে **খেলাগুলোকে প্রস্তাবকারী** বানিয়ে আবার চালান। দেখুন তো ফলাফল বদলে যায় কি না এবং দুই ক্ষেত্রেই কোনো `Blocking Pair` আছে কি না!
2. **Level 2–3 (Builder / Engineer):**
   - উপরের Python কোডটি আপডেট করে **Many-to-One Matching** (যেমন প্রতিটি কলেজে ২টি বা ৩টি করে সিট আছে) তৈরি করুন এবং একটি `is_stable()` ফাংশন লিখুন যা প্রমাণ করবে ফলাফলে কোনো Blocking Pair নেই।
3. **PhD+ (Research & Invention):**
   - **Alvin Roth (2004)**-এর *"Kidney Exchange"* পেপারটি পড়ুন এবং একটি `Directed Graph`-এ ২-ওয়ে ও ৩-ওয়ে কিডনি এক্সচেঞ্জ সাইকেল খুঁজে বের করার জন্য `Top Trading Cycles (TTC)` বা `Integer Linear Programming (ILP)` ফর্মুলেশন তৈরি করুন।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. `Commodity Market` এবং `Matching Market`-এর মধ্যে মূল পার্থক্য কী?
2. `Blocking Pair` কী? একটি Matching-এ Blocking Pair থাকলে বাস্তবে কী সমস্যা হয়?
3. `Gale-Shapley` অ্যালগরিদমে প্রস্তাবকারী (`Proposer`) হওয়া বেশি লাভজনক, নাকি গ্রহণকারী (`Receiver`) হওয়া? কেন?
4. টাকা ছাড়া কিডনি এক্সচেঞ্জ কীভাবে হাজার হাজার রোগীর জীবন বাঁচাতে পারে?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (প্রজেক্ট পার্টনার বাছাইয়ের গল্প দিয়ে ৫ বছরের শিশুকে `Deferred Acceptance` বোঝাতে পারি)।
- [ ] `Blocking Pair`, `Stability` ও `Proposer-Optimal` নীতি বুঝেছি।
- [ ] `Game Theory` ও নৈতিক সীমারেখা (`Repugnant Markets`) বিশ্লেষণ করেছি।
- [ ] **৳০ কাগজের কার্ডে Stable Marriage গেম** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: Voting Systems ও Arrow's Impossibility](../14-voting-systems-social-choice-and-arrows-impossibility/lesson-14-voting-systems-arrows-impossibility-and-collective-decisions.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
