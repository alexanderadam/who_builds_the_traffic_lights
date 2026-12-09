<!-- .slide: data-state="title" class="cover" -->

# Who Builds the Traffic Lights?

### What the automobile teaches us about AI

Berlin.rb #4, 8 Dec 2026

Alexander Adam · github.com/alexanderadam

---

<!-- .slide: class="scrim" data-background-image="assets/img/horse_street_1900.jpg" data-background-opacity="1" -->

## This is a traffic jam. 1900.

<p class="source"><a href="https://commons.wikimedia.org/wiki/File:NYC_Mulberry_Street_3g04637u.jpg">Mulberry Street, NYC, c. 1900. Library of Congress, public domain.</a></p>

---

<!-- .slide: data-background-color="#0b0b0b" class="jam2026" -->

## This is a traffic jam. 2026.

<div class="jam-mock">
<pre class="jam-term"><span class="r">&gt; /compact
  └ API Error: 529 Overloaded. Try again in a moment.
&gt; /compact
  └ API Error: 529 Overloaded. Try again in a moment.</span>
<span class="o">✻ 529 Overloaded · Retrying in 4s · attempt 4/10
  ▰▰▰▱▱▱▱▱▱▱▱▱ 18%</span></pre>
<div class="jam-status"><div class="jam-row"><span>api</span><b>Major Outage</b></div><div class="jam-barwrap"><div class="jam-bars"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="y"></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="o"></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="y"></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="y"></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="o"></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="y"></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i class="y"></i><i></i><i></i><i></i><i></i><i class="r"></i></div><div class="jam-pop fragment"><b class="d">7 Dec 2026</b><div class="st"><span class="x">&#10006;</span><span>Major outage</span><em>0 hrs&nbsp; 51 mins</em></div><small>RELATED</small><div class="rel">Elevated errors for multiple models</div></div></div><div class="jam-cap"><span>90 days ago</span><hr><span>99.8 % uptime</span><hr><span>Today</span></div></div>
</div>

---

## Show of hands

### Who used an AI tool for code this week?

### Who trusts its output without checking?

--

<p class="huge">22%</p>

of German developers trust AI output. The lowest of the top 10 countries.

<p class="source"><a href="https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey">Stack Overflow Developer Survey 2025</a></p>

---

## Tonight you get a map.

Which jobs AI takes. Where the new ones are.

---

## Hi, I'm Alex

<img src="assets/img/whys_foxes_book.webp" alt="The Why's Foxes book: why's (poignant) Guide to Ruby, stickers inside, signed by Matz" style="float:right;max-height:560px;margin-left:1em">

Rails since 2008 · runs vade.io · keeps 🦊 [Why's Foxes](https://whysfox.es)

From Germany, lives in Switzerland 🇨🇭

---

<!-- .slide: data-state="title" -->

# Act I

## The horse economy, and the fear

---

## In 1880, New York ran on 150,000 horses.

<p class="huge">41</p>

dead horses carted away. Every day.

<p class="source"><a href="https://escholarship.org/uc/item/6sm968t2">Morris, "Great Manure Crisis", escholarship.org/uc/item/6sm968t2</a> (nearly 15,000 in the year).</p>

---

<!-- .slide: data-state="title" -->
<img src="assets/img/graubuenden_autoverbot_flugblatt_1925.jpg" alt="1925 leaflet: Automobil? Nein! (Car? No!)" style="float:right;max-height:620px;margin-left:1em">

<p class="huge long">1900 to 1925</p>

## Graubünden bans the car

<p class="gloss">Graubünden (Grisons): a Swiss canton</p>

Voted on again and again. Lifted in 1925 with 52%.

<p class="source"><a href="https://www.swissinfo.ch/eng/swiss-oddities/a-curious-quirk-of-democracy-the-graub%C3%BCnden-car-ban/91456902">swissinfo</a>; <a href="https://hls-dhs-dss.ch/de/articles/013901/">Historical Dictionary of Switzerland</a>. <a href="https://commons.wikimedia.org/wiki/File:B%C3%BCndner_Autoverbot_Flugblatt_1925.jpg">Leaflet 1925: public domain</a></p>

---

## 1896: the first UK pedestrian killed by a car.

Bridget Driscoll. The coroner hoped such a thing would never happen again.

<p class="source"><a href="https://en.wikipedia.org/wiki/Death_of_Bridget_Driscoll">Wikipedia, Death of Bridget Driscoll</a>. Reported speech.</p>

---

<div class="fake-quote">"Das Automobil ist eine vorübergehende Erscheinung."<br><span class="translation">"The automobile is a passing phenomenon."</span><br>Kaiser Wilhelm II<span class="stamp">[citation needed]</span></div>

<p class="source"><a href="https://falschzitate.blogspot.com/2018/01/das-auto-ist-eine-vorubergehende.html">falschzitate.blogspot.com</a></p>

--

<div class="fake-quote">"In 50 years, London will be buried under nine feet of manure."<br>The Times, 1894<span class="stamp">[citation needed]</span></div>

<p class="source"><a href="https://en.wikipedia.org/wiki/Great_horse_manure_crisis_of_1894">Wikipedia, Great horse manure crisis of 1894</a></p>

--

<div class="fake-quote">"If I had asked people what they wanted, they would have said faster horses."<br>Henry Ford<span class="stamp">[citation needed]</span></div>

<p class="source"><a href="https://quoteinvestigator.com/2011/07/28/ford-faster-horse/">Quote Investigator: quoteinvestigator.com/2011/07/28/ford-faster-horse/</a></p>

--

<!-- .slide: class="quote" -->

We had hallucinated citations long before LLMs.

---

## Today the fear sounds the same.

"Don't lay off your hard working staff, cancel those LLM subscriptions and let people do the work."

<p class="source"><a href="https://infosec.exchange/@simonzerafa/116510912901911941">Simon Zerafa, infosec.exchange, 2026-05-03</a></p>

---

<!-- .slide: data-state="title" -->

# Act II

## Invented, popularised, industrialised

---

<img src="assets/img/bertha_benz_1871.jpg" alt="Bertha Benz, portrait around 1871" style="float:right;max-height:520px;margin-left:1em">

## The first car mechanic was a woman with a hatpin.

Bertha Benz drove the Benz car from Mannheim to Pforzheim, about 106 km, with her sons. The hatpin cleared the fuel line, a garter insulated the ignition.

<p class="source"><a href="https://en.wikipedia.org/wiki/Benz_Patent-Motorwagen">Benz patent 1886 (Wikipedia)</a>. <a href="https://www.zeno.org/Naturwissenschaften/M/Benz,+Carl+Friedrich/Lebensfahrt+eines+deutschen+Erfinders/Wir+fahren+in+die+Welt!">Bertha Benz memoir, 1925</a>. <a href="https://commons.wikimedia.org/wiki/File:Berthabenzportrait_%28cropped%29.jpg">Portrait: public domain</a>.</p>

---

<!-- .slide: data-background-image="assets/img/ford_line_1913.jpg" data-background-opacity="0.25" -->
<p class="huge long">12.5 h to 2 h 38 min</p>

Chassis labour after the moving line, 1913. Model T price: $850 in 1908, $260 by the mid 1920s.

<p class="source"><a href="https://www.nber.org/system/files/working_papers/w2101/w2101.pdf">Raff & Summers, NBER w2101: nber.org/system/files/working_papers/w2101/w2101.pdf</a></p>

--

<p class="huge">370%</p>

Ford, 1913: for every 100 jobs, 370 new hires in one year. People kept quitting.

The fix: $5 a day, about double the pay. Only if you lived by Ford's rules.

<p class="source"><a href="https://www.nber.org/system/files/working_papers/w2101/w2101.pdf">Raff & Summers, NBER w2101</a> (NBER: US National Bureau of Economic Research). The Henry Ford museum says 380%.</p>

---

<p class="big">"Any customer can have a car painted any colour that he wants so long as it is black."</p>

Henry Ford, My Life and Work, 1922. This one is real.

<p class="source"><a href="https://en.wikiquote.org/wiki/Henry_Ford">Wikiquote, Henry Ford: en.wikiquote.org/wiki/Henry_Ford</a></p>

--

<div class="purple-mock"><b>Any UI</b><span>as long as it's a purple gradient</span></div>

--

## Once the base is a commodity, taste wins.

GM beat Ford with choice, credit and yearly models. Ford shut down for six months in 1927.

<p class="gloss">GM: General Motors, the group behind Chevrolet, Buick and Cadillac</p>

<p class="source"><a href="https://www.nber.org/system/files/working_papers/w31454/w31454.pdf">Hausman, Rhode et al., NBER w31454: nber.org/system/files/working_papers/w31454/w31454.pdf</a></p>

---

## The car and AI, side by side.

Same steps, about 130 years apart.

| Step                         | Car                  | AI                      |
| ---------------------------- | -------------------- | ----------------------- |
| 1. The invention             | Benz patent, 1886    | Transformer paper, 2017 |
| 2. Normal people see it work | Bertha's drive, 1888 | ChatGPT, 2022           |
| 3. Cheap enough for everyone | Model T, 1908        | Open weights, now       |

<p class="source"><a href="https://en.wikipedia.org/wiki/Benz_Patent-Motorwagen">Wikipedia, Benz Patent-Motorwagen</a>. <a href="https://arxiv.org/abs/1706.03762">Vaswani et al. 2017</a>. <a href="https://openai.com/index/chatgpt/">OpenAI, 2022</a>.</p>

---

## Every country wants its own car brand.

<div class="brands">
<p>🇫🇷 <span class="fragment custom strike" data-fragment-index="1">Citroën</span><span class="fragment ai" data-fragment-index="1">Mistral</span></p>
<p>🇩🇪 <span class="fragment custom strike" data-fragment-index="2">Mercedes, BMW</span><span class="fragment ai" data-fragment-index="2">Aleph Alpha</span></p>
<p>🇨🇭 <span class="fragment custom strike" data-fragment-index="3">(none)</span><span class="fragment ai" data-fragment-index="3">Apertus</span></p>
</div>

<p class="source"><a href="https://techcrunch.com/2026/09/08/mistral-raises-e3b-as-sovereign-ai-becomes-big-business/">TechCrunch 2026-09-08</a> and <a href="https://techcrunch.com/2026/04/25/why-cohere-is-merging-with-aleph-alpha/">2026-04-25</a>. <a href="https://ethz.ch/en/news-and-events/eth-news/news/2025/09/press-release-apertus-a-fully-open-transparent-multilingual-language-model.html">ETH Zurich 2025</a>.</p>

---

<p class="huge long">415 to 945 TWh</p>

<p class="gloss">TWh: terawatt hours. 945 TWh is about what all of Japan uses in a year.</p>

Horses had manure. AI has data centres: 2024, and the 2030 base case.

<p class="source"><a href="https://www.iea.org/reports/energy-and-ai/executive-summary">IEA (International Energy Agency), Energy and AI, Apr 2025</a>. The report notes large uncertainties.</p>

---

<!-- .slide: data-state="title" -->

# Act III

## The jobs nobody predicted

---

## Show of hands

### Whose job did not exist in 2004?

---

## Did the farriers become mechanics?

Manuel Darcemont's great-great-grandfather did.

<p class="source"><a href="https://manuel.darcemont.fr/posts/the-last-time-my-family-was-replaced-by-technology/">Manuel Darcemont, 2026-09-30</a>. He admits survivorship bias.</p>

--

## Most blacksmiths did not become mechanics.

A new trade, trained in vocational schools, by the 1920s.

<p class="source"><a href="https://muse.jhu.edu/article/236978">Kevin Borg, Auto Mechanics (2007), review: muse.jhu.edu/article/236978</a></p>

---

## Firms did adapt.

|                                  | Made                            | Then                           |
| -------------------------------- | ------------------------------- | ------------------------------ |
| 🇫🇷 Peugeot                       | pepper mills, corsets, bicycles | cars, 1889                     |
| 🇩🇪 Opel                          | sewing machines, 1862           | cars, 1899                     |
| 🇩🇪 NSU, today Audi               | knitting machines, 1873         | cars, 1905                     |
| 🇨🇿 Laurin & Klement, today Škoda | bicycles, 1895                  | cars, 1905                     |
| 🇨🇭 Saurer                        | embroidery machines             | trucks, 1903                   |
| 🇬🇧 Hooper                        | royal carriages, since 1805     | the first royal car body, 1900 |

<p class="gloss">NSU: named after its town, Neckarsulm. Saurer: Swiss machine maker from Arbon. Hooper: London coachbuilder.</p>

<p class="source">Wikipedia: <a href="https://en.wikipedia.org/wiki/Peugeot">Peugeot</a>, <a href="https://en.wikipedia.org/wiki/Opel">Opel</a>, <a href="https://en.wikipedia.org/wiki/NSU_Motorenwerke">NSU</a>, <a href="https://en.wikipedia.org/wiki/Laurin_%26_Klement">Laurin &amp; Klement</a>, <a href="https://en.wikipedia.org/wiki/Saurer">Saurer</a>, <a href="https://en.wikipedia.org/wiki/Hooper_%28coachbuilder%29">Hooper</a></p>

---

## The boiler inspectors took on cars.

TÜV: steam boilers in 1866 and 1872. Cars in 1904.

<p class="gloss">TÜV (Technischer Überwachungsverein): technical inspection association, the German MOT</p>

<p class="source"><a href="https://www.tuv.com/world/en/about-us/history/">TÜV Rheinland history: tuv.com/world/en/about-us/history/</a></p>

---

<!-- .slide: data-background-image="assets/img/potsdamer_platz_1925.png" data-background-opacity="0.35" -->

## 15 December 1924, Potsdamer Platz: Germany's first traffic light.

An officer inside, switching by hand. Serious crash on day one.

<p class="source"><a href="https://www.tagesspiegel.de/berlin/die-ampel-wird-100-jahre-alt-am-15-dezember-1924-ging-der-verkehrsturm-auf-dem-potsdamer-platz-in-betrieb-12862585.html">Tagesspiegel</a>; <a href="https://de.wikipedia.org/wiki/Verkehrsturm_am_Potsdamer_Platz">de.wikipedia</a>. Photo: M. Missmann 1925, public domain.</p>

--

<!-- .slide: class="quote" -->

First day in production, first incident.

---

<!-- .slide: data-background-image="assets/img/avus_1921.jpg" data-background-opacity="0.35" -->

## Berlin, 1921: the first road for cars only in Europe.

AVUS. Later part of the A115.

<p class="gloss">AVUS: Automobil-Verkehrs- und Übungsstraße, car traffic and practice road. A115: a Berlin motorway.</p>

<p class="source"><a href="https://www.berlin.de/en/attractions-and-sights/5317411-3104052-avus.en.html">berlin.de, AVUS</a>. Photo: Agence Rol, Gallica (BnF), public domain.</p>

--

## A traffic psychologist drew the Ampelmännchen.

<div class="pair"><img src="assets/img/ampelmaennchen_stop.jpg" alt="Red East Berlin Ampelmännchen, standing"><img src="assets/img/ampelmaennchen_go.jpg" alt="Green East Berlin Ampelmännchen, walking"></div>

Karl Peglau, 1961. A company followed in 1996, and an early shop in the Hackesche Höfe.

<p class="gloss">Ampelmännchen: little traffic light man</p>

<p class="source"><a href="https://de.wikipedia.org/wiki/Karl_Peglau">Wikipedia, Karl Peglau</a> · <a href="https://ampelmann.de/en/a-brand-with-a-history/">ampelmann.de</a> · Photos: Wikimedia Commons, CC0</p>

--

## "Jaywalking" was an insult for country people.

The car lobby gave it legal force in the 1920s.

<p class="source"><a href="https://en.wikipedia.org/wiki/Jaywalking">Wikipedia, Jaywalking</a>. Norton, Street Rivals, 2007. The word is from about 1909.</p>

--

<img src="assets/img/michelin_guide_1900.jpg" alt="Cover of the 1900 Michelin guide" style="float:right;max-height:620px;margin-left:1em">

## A tyre company gave away 35,000 travel guides.

Michelin, 1900. More driving, more worn tyres. Today: restaurant stars.

<p class="source"><a href="https://en.wikipedia.org/wiki/Michelin_Guide">Wikipedia, Michelin Guide</a>. <a href="https://commons.wikimedia.org/wiki/File:Guidem_michelin_1900.jpg">Cover 1900: public domain</a></p>

---

## The map

| Car world          | AI world                                   | Who could build it    |
| ------------------ | ------------------------------------------ | --------------------- |
| Harness maker      | Agent harnesses, tool loops                | you, probably already |
| Workshop, mechanic | Repairing AI-built codebases               | Rails rescue shops    |
| Gas station        | Inference hosting, local models            | infra people          |
| Roads, AVUS        | Protocols, sandboxes, CI for agents        | platform teams        |
| Traffic lights     | Guardrails, permissions, injection defence | security folks        |
| Driving school     | Teaching juniors to work with agents       | educators, seniors    |
| TÜV, DEKRA         | Evals, audits, red teaming, AI Act         | QA, RSpec people      |
| Insurance          | AI liability                               | lawyers, actuaries    |
| Michelin guide     | Benchmarks, curation                       | writers, reviewers    |
| Tuning culture     | Fine-tuning, open weights                  | hackers               |
| Ampelmann shop     | The business nobody can predict yet        | you                   |

--

<!-- .slide: class="quote" -->

The car's lasting jobs grew around it, not inside it.

---

<p class="huge">28,564</p>

new IT service trade registrations in Germany, Jan to Aug 2026. More than any full year since 2015.

<p class="source">Destatis (German Federal Statistical Office), via <a href="https://github.com/customermates/data-gewerbeanzeigen">customermates/data-gewerbeanzeigen</a>. Provisional. Says nothing about income.</p>

--

## Programmers down, developers up.

<p class="huge">-7% / +10%</p>

US programmers, and software developers incl. QA and testers. Projected 2025 to 2035.

<p class="source"><a href="https://www.bls.gov/ooh/computer-and-information-technology/computer-programmers.htm">BLS (US Bureau of Labor Statistics) Occupational Outlook Handbook</a>, <a href="https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm">2025 to 2035</a></p>

--

## IBM says it will triple US entry-level hiring.

The jobs change: AI does more of the routine work, new hires do more of the thinking and checking. February 2026.

<p class="source"><a href="https://www.ibm.com/think/news/entry-level-roles-get-reset-ai">IBM Think: ibm.com/think/news/entry-level-roles-get-reset-ai</a>. No baseline disclosed.</p>

---

<!-- .slide: data-state="title" -->

# Act IV

## Mechanic becomes Mechatroniker, and where the analogy breaks

<p class="gloss">Mechatroniker: mechatronics technician, mechanic plus electronics</p>

---

## Cars got computers. In 2003 two trades merged into one.

Kfz-Mechaniker and Kfz-Elektriker became Kfz-Mechatroniker.

<p class="gloss">Car mechanic and car electrician became car mechatronics technician. Kfz = Kraftfahrzeug, motor vehicle.</p>

<p class="source"><a href="https://www.bibb.de/dokumente_archiv/pdf/wd_82_evaluation_gestreckte_abschlusspruefung_fahrzeugtechnische_berufe.pdf">BIBB (German Federal Institute for Vocational Training)</a>, in force 1 Aug 2003. <a href="https://en.wikipedia.org/wiki/On-board_diagnostics">OBD-II (on-board diagnostics, the car's diagnosis port): Wikipedia</a>.</p>

---

<p class="huge">14x</p>

lower road risk per mile than in 1925, while miles driven went up 27x.

<p class="source">FHWA (US Federal Highway Administration) table via <a href="https://en.wikipedia.org/wiki/Motor_vehicle_fatality_rate_in_U.S._by_year">en.wikipedia.org/wiki/Motor_vehicle_fatality_rate_in_U.S._by_year</a> (1925 vs 2024)</p>

---

<p class="huge">19% slower</p>

What the data says: experienced devs with AI in early 2025. They felt 20% faster.

<p class="source"><a href="https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/">METR (Model Evaluation and Threat Research, a nonprofit that tests AI), 2025-07-10</a>. 16 devs, 246 tasks, early-2025 tools.</p>

--

## The 2026 follow-up: no clear answer.

Devs from the first study came back. With AI they took about 18% less time.

But the real effect could be anything from 38% faster to 9% slower. And many refused to work without AI at all.

<p class="source"><a href="https://metr.org/blog/2026-02-24-uplift-update/">METR, 2026-02-24: metr.org/blog/2026-02-24-uplift-update/</a>. METR calls the evidence "very weak".</p>

--

## AI amplifies what is already there.

DORA 2025: "AI doesn't fix a team; it amplifies what's already there."

<p class="gloss">DORA: DevOps Research and Assessment, Google’s yearly study of software teams</p>

<p class="source"><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report">DORA 2025: cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report</a></p>

--

<p class="huge">35%</p>

of real Fizzy feature runs solved by the best model. 53% at max effort.

<p class="source">Agents on Rails, <a href="https://rubyonrails.org/2026/9/9/agents-on-rails-stage-2">stage 2</a> and <a href="https://rubyonrails.org/2026/9/21/agents-on-rails-maximum-effort-and-deepseek-4-1-flash">max effort</a> posts, rubyonrails.org. 20 tickets, 3 tries each.</p>

--

<p class="huge">45%</p>

of AI-generated code samples had security flaws.

<p class="source"><a href="https://www.veracode.com/blog/ai-generated-code-security-risks/">Veracode (a code security company) GenAI Code Security Report 2025</a>. Java, Python, C#, JS. No Ruby.</p>

--

<!-- .slide: class="quote" -->

Typing got cheap. Knowing when it's done didn't.

---

## Where the analogy breaks. One: speed.

Horses took about 40 years to fall from their peak to 3 million. Three years after ChatGPT, 84% of developers use or plan to use AI.

<p class="source"><a href="https://www.nber.org/system/files/working_papers/w7947/w7947.pdf">Olmstead &amp; Rhode, NBER w7947</a>. <a href="https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey">Stack Overflow 2025</a>.</p>

--

## Two: horses could not retrain.

Horses and mules peaked at 26.7 million in 1918, ten years after the Model T.

<p class="source"><a href="https://www.nber.org/system/files/working_papers/w7947/w7947.pdf">Olmstead &amp; Rhode, NBER w7947</a>. <a href="https://en.wikiquote.org/wiki/Wassily_Leontief">Leontief, 1983</a>.</p>

--

## People can retrain. But the first rung is breaking.

Young people (22 to 25) in jobs where AI can do a lot: 13 to 16% fewer of them work in those jobs.

<p class="gloss">Compared to young people in jobs where AI helps less.</p>

<p class="source"><a href="https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/">Brynjolfsson et al., Canaries in the Coal Mine</a>. It shows a drop, it does not prove AI caused it.</p>

--

## Three: most roads were public.

AI's roads mostly belong to companies. Apertus is the exception.

<p class="source"><a href="https://ethz.ch/en/news-and-events/eth-news/news/2025/09/press-release-apertus-a-fully-open-transparent-multilingual-language-model.html">Apertus, ETH Zurich (Swiss Federal Institute of Technology)</a>.</p>

---

<div class="fake-quote">"History doesn't repeat itself, but it often rhymes."<br>Mark Twain<span class="stamp">[citation needed]</span></div>

<p class="source"><a href="https://quoteinvestigator.com/2014/01/12/history-rhymes/">Quote Investigator</a>. Earliest close match: Theodor Reik, 1965.</p>

---

## The car did not need more carriage builders.

It needed mechanics, roads, rules and traffic lights.

--

## Which row of the map would you build?

--

<!-- .slide: class="quote" -->

Go build AI's traffic lights.

---

<!-- .slide: data-state="title" class="closing" -->

# Who builds the traffic lights?

The car's lasting jobs grew around it, not inside it.

**Go build AI's traffic lights.**

<div class="contact">
<img src="assets/img/qr_github.svg" alt="QR code: github.com/alexanderadam">
<div>
<ul>
<li><a href="https://ruby.social/@alexanderadam">@alexanderadam@ruby.social</a></li>
<li><a href="https://bsky.app/profile/alexanderadam.bsky.social">@alexanderadam.bsky.social</a></li>
<li><a href="https://github.com/alexanderadam">github.com/alexanderadam</a></li>
<li><a href="https://www.linkedin.com/in/alexander-adam-ch">linkedin.com/in/alexander-adam-ch</a></li>
</ul>
<p><a href="https://berlinrb.org/">berlinrb.org</a><br>Slides and sources: <a href="https://alexanderadam.github.io/who_builds_the_traffic_lights/">alexanderadam.github.io/who_builds_the_traffic_lights</a><br>🦊 Sign the Why's Foxes book tonight</p>
</div>
</div>

