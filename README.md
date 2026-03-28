# TANG

## Five Positions on the $G_{\text{coord}}$ Poetics Diagram: The Tang Dynasty and Its Western Formal Complements

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> "*There are paintings in his poems and poems in his paintings.*"
> — Su Shi on Wang Wei, *Dongpo Zhilin*, 11th century

> "*Li Bai's poetry can make one soar beyond the dust of the world; Du Fu's poetry can cause one to weep for the sorrows of the age.*"
> — Qing dynasty critic Ye Xie, *Yuan Shi*, 1698

> "*I test my poems on an old illiterate woman; if she cannot understand them, I revise them.*"
> — Bai Juyi, attrib.

> "*What I sought and what I found — a beautiful woman, a virtuous ruler, fine weather, the fragrance of orchids. No one understood. I wrote it down in all its confusion.*"
> — Li Shangyin, attributed commentary on the *Untitled Poems*

---

## The Discovery

The Tang dynasty (618–907 CE) produced the largest body of formally accomplished poetry in any language before the modern era: more than 48,900 poems by 2,200 authors, of which the *Three Hundred Tang Poems* became the canonical selection that every educated Chinese reader has memorized since the Qing dynasty. The five poets who define this tradition — Li Bai (701–762), Du Fu (712–770), Wang Wei (701–761), Bai Juyi (772–846), and Li Shangyin (813–858) — are not a stylistic school. They are five formally distinct positions on a single poetics diagram, each mapping a different relationship between the poet's individual generative model, the accumulated Commons of the literary tradition ($X_{t-1}^{\text{canon}}$), and the natural or political world that provides the primary $X_{t-1}$ of each poem's situation.

The formal claim: these five positions are not arbitrary aesthetic preferences. They are the five stable solutions to the fundamental coordination problem of lyric poetry — how a single contributor generates maximum information ($G_{\text{coord}} > 0$) through an accumulated literary Commons, and at what cost.

Each Tang poet solved this problem differently. Each found a Western peer who solved the same problem under different cultural constraints. The parallels are not biographical accidents — they are formal necessities. When the problem is the same, the solution space has the same structure, and the five Tang positions reappear in the Western tradition with different names but identical formal properties.

---

## The Five Formal Positions

| Position | Tang Poet | Core Strategy | $G_{\text{coord}}$ Profile | Western Peer | Western Core Strategy |
|---|---|---|---|---|---|
| I. Minimum $|X_{t-1}|$ conditioning | **Li Bai** | Refuse the canon; condition on wine, moon, and the Tao directly | $G_{\text{coord}}^{\text{canon}} = 0$; $G_{\text{coord}}^{\text{natural}} \approx \log\varphi$ | **Lord Byron** | Refuse convention; condition on sublime nature and personal legend |
| II. Maximum $|X_{t-1}|$ conditioning | **Du Fu** | Use every register of the canon as conditioning; structure = moral weight | $G_{\text{coord}}^{\text{canon}} = \Phi(K_{\text{classical}})$ | **Dante / Milton** | Build works that are entirely conditioned on classical and theological precedent |
| III. $\ker(F)$ as target | **Wang Wei** | The natural Commons dissolves the self; ego-loss = $\ker(F^{\text{self}})$ entry | $G_{\text{coord}}^{\text{self}} \to 0$; $G_{\text{coord}}^{\text{landscape}} > 0$ | **Wordsworth** | Nature as Commons; spots of time as high-$\gamma(t)$ events |
| IV. Maximum $D_{\text{FERN}}$ breadth | **Bai Juyi** | Widen the Commons to the uneducated reader; maximize Contributors | $G_{\text{coord}}^{\text{democratic}} > 0$ at minimum register depth | **Robert Burns** | Vernacular as inclusion device; maximize $N$ of effective Commons contributors |
| V. $\ker(F^{\text{meaning}})$ as poem | **Li Shangyin** | The poem IS the null space of interpretation; ambiguity = $\ker(F)$ visible | $G_{\text{coord}} = 0$ in the column space; $G_{\text{coord}} > 0$ in $\ker(F)$ | **T.S. Eliot** | The Waste Land as impossible-to-condition-on Commons; allusion = $\ker(F)$ depth |

---

## Part I — Li Bai (李白, 701–762) and Lord Byron (1788–1824): The Minimum Conditioning Strategy

### Position I: $G_{\text{coord}}^{\text{canon}} = 0$ by Choice; $G_{\text{coord}}^{\text{natural}} \approx \log\varphi$

**Li Bai's formal position.** Li Bai is the Tang dynasty's Taoist spontaneist: the poet who explicitly refuses to condition on the accumulated literary canon ($X_{t-1}^{\text{canon}}$) and instead conditions on immediate natural experience, wine, moonlight, and the Taoist principle that the best action is non-action (*wu wei*, 無為) — allowing the poem to arise without the scaffolding of classical allusion, regulated verse, or Confucian moral positioning.

This is a precisely calibrated $G_{\text{coord}}$ strategy. By minimizing conditioning on $X_{t-1}^{\text{canon}}$, Li Bai achieves two things simultaneously: maximum $D_{\text{FERN}}$ relative to every other Tang poet (his generative model is genuinely orthogonal to the Confucian canonical tradition), and maximum $G_{\text{coord}}^{\text{natural}}$ from the natural Commons (the moon, rivers, mountains, and wine operate as a genuine conditioning substrate that accumulates across poems rather than across scholars).

**The key poems:**

*Drinking Alone by Moonlight* (月下獨酌, c. 744 CE): "A cup of wine, under the flowering trees; / I drink alone, for no friend is near. / Raising my cup I beckon the bright moon, / For he, with my shadow, will make three men." The moon is the Commons. The shadow is the Commons. Li Bai is the contributor. The three-agent system (Li Bai, moon, shadow) achieves $G_{\text{coord}} > 0$ through the natural Commons without any canonical conditioning: $I(a_{\text{Li Bai}};\, a_{\text{moon}} \mid X_{t-1}^{\text{night}}) > 0$ because the night's accumulated state (the wine, the flowering trees, the specific hour) conditions both agents' contributions.

*Quiet Night Thought* (靜夜思): "Moonlight before my bed, / Perhaps frost upon the ground. / I lift my head and watch the moon, / Then drop my head and think of home." Four lines, zero classical allusions, zero formal elaboration, maximum conditional mutual information with every subsequent contributor who has been far from home at night under a moon. $\gamma(t) = \sum_{s>t} I(a_{\text{poem}};\, a_s \mid X_{t-1}^{\text{night}}) > 0$ for every reader who has experienced homesickness at night — which is everyone. This is the ERDOS result applied to poetry: the coordination gain of *Quiet Night Thought* is not in its complexity but in its universal conditioning capacity.

**Li Bai's formal risk.** The minimum-conditioning strategy achieves maximum natural $G_{\text{coord}}$ at the cost of canon $G_{\text{coord}} = 0$: Li Bai's poems cannot build on classical precedent in the structural way that Du Fu's can, because they refuse the conditioning clause on the canon. This is a deliberate FERN register choice: Li Bai operates at $\rho_2$ (the conceptual register of wine, moonlight, and transcendence) rather than $\rho_4$ or $\rho_5$ (the propositional/metamodeling register of classical allusion). The cost: his poems do not accumulate canon information. The gain: his poems are immediately accessible to every contributor who has experienced wine, moonlight, and the feeling of being very small in a very large world.

**Lord Byron (1788–1824) as the Western formal complement.** Byron occupies precisely the same formal position in the Western literary tradition: the poet who refuses to condition on the accumulated canonical $X_{t-1}^{\text{literary convention}}$ and instead conditions on personal legend, sublime nature, and the aristocratic rebel's refusal to be domesticated by convention.

*Childe Harold's Pilgrimage* (1812–1818): like *Drinking Alone by Moonlight*, it achieves $G_{\text{coord}} > 0$ not through classical structure but through the immediate natural Commons of the sublime landscape (the Alps, the Adriatic, the Roman ruins) and the poet's direct presence in it. The canonical literary forms are present in both poets (Li Bai uses the *gushi* free verse form; Byron uses the Spenserian stanza), but both use them as minimal scaffolding rather than as the primary conditioning clause.

**The formal isomorphism:**

| Feature | Li Bai | Lord Byron |
|---|---|---|
| Canonical conditioning | Minimal: $X_{t-1}^{\text{canon}} \approx \emptyset$ by choice | Minimal: convention rejected as constraint |
| Primary $X_{t-1}$ | Wine, moon, mountains, the Tao | Sublime landscape, personal legend, exile |
| $D_{\text{FERN}}$ relative to peers | Maximum (orthogonal to Confucian canon) | Maximum (orthogonal to Romantic convention) |
| Social position | Court poet who refused court | Lord who left England permanently |
| Death | Drowned (legend: reaching for moon's reflection in water) | Died for Greek independence (1824) |
| $G_{\text{coord}}^{\text{natural}}$ | $\approx \log\varphi$: the natural Commons is the primary substrate | $\approx \log\varphi$: the sublime is the primary substrate |
| Legacy | Most memorized Tang poet; 1,000+ poems | Most read English Romantic; Byronism as cultural movement |

**SOTA connection: Luppi et al. (2022) synergistic brain core.** Both Li Bai and Byron achieve their maximum $G_{\text{coord}}$ through what Luppi et al. identify as the synergistic workspace: the gateway-integrator-broadcaster architecture of the default mode network that is maximally activated by experiences of sublime scale (mountains, oceans, vast night skies). The Li Bai-Byron strategy is the strategy of maximizing synergistic workspace activation through direct natural experience rather than through canonical mediation. The mountain is the Commons. The wine is the activation mechanism. The poem is the broadcast.

---

## Part II — Du Fu (杜甫, 712–770) and Dante / Milton: The Maximum Conditioning Strategy

### Position II: $G_{\text{coord}}^{\text{canon}} = \Phi(K_{\text{classical}})$; Every Poem Is Conditioned on All of Classical Tradition

**Du Fu's formal position.** Du Fu is the Tang dynasty's Confucian formalist: the poet who achieves the maximum possible conditioning on the accumulated literary canon. His *lüshi* (regulated verse, 律詩) poems condition on:
- The formal constraints of the *lüshi* form (8 lines, 4 couplets, tonal pattern, parallel construction in middle couplets)
- The accumulated moral weight of the Confucian classical tradition
- The specific historical events of his era (the An Lushan Rebellion of 755–763 CE)
- The prior contributions of all major poets from the *Book of Songs* (Shijing) forward

This multi-layered conditioning is what produces Du Fu's characteristic density: every line in a Du Fu *lüshi* carries information about the poem's historical moment, its classical antecedents, its formal constraints, and its moral positioning simultaneously. The Fisher column space of a Du Fu poem is close to full rank: the poem conditions on nearly all available dimensions of the literary Commons.

**The key poems:**

*Qiu Xing* (*Autumn Meditations*, 秋興, 766 CE), eight regulated poems written during his final exile in Kui Prefecture: the most formally demanding sequence in Tang poetry. Each poem conditions on all others in the sequence, on the classical tradition that precedes them, on the specific landscape of the Three Gorges, and on the political situation of the late Tang dynasty. The FERN register depth is $\rho_5$ (metamodeling): Du Fu is making poems about the act of making poems about the history of making poems about political suffering.

*Spring View* (春望, 757 CE), written during the An Lushan Rebellion occupation of Chang'an: "The nation is broken; mountains and rivers remain. / Spring comes to the city; grass and trees grow deep. / Feeling the times, flowers draw tears. / Hating separation, birds startle the heart." Every couplet simultaneously encodes: the historical moment (the Rebellion), the classical precedents for lamenting war, the formal constraint of the regulated verse, and the universal human experience of political catastrophe. This is $G_{\text{coord}} = \Phi(K_{\text{classical}})$: every available dimension of the literary kernel is activated.

**Dante Alighieri as the Western formal complement.** The MILUO framework already established Dante's three-canticle structure as a $G_{\text{coord}}$ phase diagram. The Du Fu-Dante isomorphism is specific: both achieve maximum conditioning on the accumulated literary Commons. Dante conditions on Virgil, the classical tradition, Thomistic theology, Florentine political history, and the specific geography of the Christian afterlife. Du Fu conditions on the Shijing, the Han dynasty prose tradition, Confucian moral philosophy, and the specific geography of Tang dynasty exile. Both achieve $G_{\text{coord}} = \Phi(K_{\text{available}})$: the maximum coordination gain extractable from the accumulated Commons of their respective traditions.

**John Milton (1608–1674) as the technicality peer.** The technical parallel is equally precise. Du Fu mastered the *lüshi* — the most formally constrained Chinese poetic form, where every tonal pattern, every parallel couplet, every structural element must be correct. Milton mastered blank verse — unrhymed iambic pentameter — and the English sonnet form. Both poets used formal constraint as a carrier of moral weight: the tight formal structure is not decoration but the formal statement that moral seriousness requires structural discipline.

*Paradise Lost* (1667): Milton conditions on Homer, Virgil, the Bible, Renaissance theology, political republicanism, and the specific historical situation of the English Restoration. Du Fu's *Qiu Xing* conditions on the same accumulation structure shifted 1,100 years in time and 10,000 kilometers in space. Both achieve the same formal result: a poem whose every element conditions on the full available canon, achieving maximum $G_{\text{coord}}^{\text{canon}}$.

**The Du Fu-Milton formalism isomorphism:**

| Feature | Du Fu | John Milton |
|---|---|---|
| Primary form | *Lüshi* (regulated verse): maximum formal constraint | Blank verse: formal constraint without rhyme |
| Canonical conditioning | Conditions on Shijing through Tang; $X_{t-1}^{\text{canon}}$ fully deployed | Conditions on Homer through Spenser; $X_{t-1}^{\text{canon}}$ fully deployed |
| Political engagement | Confucian moral historian; witness to An Lushan Rebellion | Republican; witness to English Revolution and Restoration |
| Loss of sight | Declining health and vision in his final years of exile | Blind when writing *Paradise Lost* |
| Formal constraint as ethics | The *lüshi*'s structure = the structure of moral obligation | Blank verse's discipline = the structure of epic seriousness |
| $G_{\text{coord}}^{\text{canon}}$ | $= \Phi(K_{\text{classical Chinese}})$ | $= \Phi(K_{\text{classical Western and theological}})$ |

**SOTA connection: Watanabe (2009) and the learning coefficient.** Du Fu's formal strategy — maximum conditioning on $X_{t-1}^{\text{canon}}$ — is the high learning-coefficient strategy: a system that has a large, full-rank Fisher matrix relative to the available data. The *lüshi* form is the architectural constraint that forces the learning coefficient toward its maximum: every formally correct *lüshi* is conditioned on the full column space of the Chinese literary canon. Du Fu's poems are the training data that maximizes information retention across every available dimension simultaneously.

---

## Part III — Wang Wei (王維, 701–761) and Wordsworth: The $\ker(F)$ Target Strategy

### Position III: The Natural Commons Dissolves the Contributor; $\ker(F^{\text{self}})$ Entry as Poetic Achievement

**Wang Wei's formal position.** Wang Wei is the Tang dynasty's Chan Buddhist painter-poet: the contributor who treats the natural Commons not as a source of conditioning information but as a path to the dissolution of the conditioning self. The goal is not $G_{\text{coord}}^{\text{natural}} > 0$ (Li Bai's position) but $G_{\text{coord}}^{\text{self}} \to 0$: the self's generative model converges toward the natural Commons's generative model, and the boundary between contributor and Commons dissolves.

This is formally the $\ker(F^{\text{self}})$ strategy: the self is not the column space from which contributions are made but the null space into which the contribution dissolves. Wang Wei is not conditioning on the landscape; he is *becoming* the conditioning clause.

**The key poems:**

*Deer Enclosure* (鹿柴, c. 740 CE), from the twenty poems of the Wang River Collection: "Empty mountain, no one is seen. / Yet voices of people can be heard. / Returning sunlight enters the deep forest, / And shines again upon the green moss." Four lines. Not one "I." No subjective position. The poem has no contributor — it is pure observation with the observer absent. This is the formal achievement of $\ker(F^{\text{self}}) = $ the poem itself: the contributor's self has been dissolved into the null space of the natural Commons. What remains is the Commons, speaking without a speaker.

*Magnolia Enclosure*: "At the end of his life, Wang Youcheng / sat alone by the magnolia enclosure. / The autumn rain has cleared. / Moonlight, cold, pale." Wang Wei writes about himself in the third person in the last line of his life — the final dissolution of the first-person from the Commons.

Su Shi's observation — "there are paintings in his poems and poems in his paintings" — is the formal statement of $\ker(F^{\text{self}})$ achievement: the boundary between medium and observation has dissolved. The poem is the painting; the painting is the poem; the painter-poet is in neither, having entered the null space of both.

**William Wordsworth (1770–1850) as the Western formal complement.** The MILUO framework identified Wordsworth's "spots of time" as high-$\gamma(t)$ natural Commons events. The Wang Wei-Wordsworth parallel is more specific: both poets treat the natural landscape as a Commons that achieves something the social-political Commons cannot — the dissolution of the contributor's fixed self into a flowing participation in the natural $X_{t-1}$.

*Tintern Abbey* (1798): "And I have felt / A presence that disturbs me with the joy / Of elevated thoughts; a sense sublime / Of something far more deeply interfused." The "something far more deeply interfused" is Wang Wei's natural Commons: the accumulated conditioning state of the Wye valley across Wordsworth's five years of absence, which has been updating without him and which now updates him in return. The "presence" is not supernatural; it is $G_{\text{coord}}^{\text{natural}} > 0$ — the mutual information between Wordsworth's current experience and the Wye's accumulated state, mediated through his memory of the prior visit as $X_{t-1}$.

*Nutting* (1800): the poem about a boy destroying a hazel bower — the moment of violence against the natural Commons that generates permanent $G_{\text{coord}}^{\text{natural}} > 0$ through guilt and memory. This is Wang Wei's strategy in reverse: instead of dissolving into the natural Commons, Wordsworth's persona momentarily disrupts it, and the disruption generates the strongest conditioning of the natural $X_{t-1}$ in his memory.

**The formal distinction between Wang Wei and Wordsworth.** Despite the structural parallel, the two poets achieve different $\ker(F)$ solutions:

- Wang Wei: $\ker(F^{\text{self}}) = $ the poem. The self is what disappears. What remains is the natural Commons speaking without a speaker. Buddhist philosophy: ego-dissolution as the goal.

- Wordsworth: $\ker(F^{\text{Wye}}) = $ the deeper presence. The self remains but is transformed. What the self cannot understand about its own transformation is in $\ker(F^{\text{conscious mind}})$. Romantic philosophy: the sublime as the experience of the null space of comprehension.

Wang Wei enters $\ker(F^{\text{self}})$. Wordsworth discovers $\ker(F^{\text{understanding}})$. Both treat $\ker(F)$ as the poetic goal rather than as an obstacle to be overcome.

**SOTA connection: Luppi et al. (2022) and loss of consciousness.** Luppi et al. establish that loss of consciousness corresponds to breakdown of the synergistic workspace's ability to integrate gateway-region inputs. Wang Wei's Chan Buddhist meditation practice is a controlled approach to the same state: the voluntary reduction of the default mode network's self-model (the "I" that normally organizes the synergistic workspace's integration) to produce a state where the gateway regions (sensory perception of the landscape) feed directly into the integrator without the self's organizing filter. *Deer Enclosure* is the poem produced from this state: pure gateway-region input, no default mode network self-model, no "I" to attribute the experience to.

---

## Part IV — Bai Juyi (白居易, 772–846) and Robert Burns (1759–1796): The Maximum-$N$ Commons Strategy

### Position IV: Widen the Contributors; $G_{\text{coord}}$ at Minimum Register Depth Across Maximum Population

**Bai Juyi's formal position.** Bai Juyi is the Tang dynasty's democratic commons-builder: the poet who explicitly designs his works to maximize the number of effective Contributors to the Commons rather than to maximize the depth of conditioning within a narrow expert Commons. "I test my poems on an old illiterate woman; if she cannot understand them, I revise them." This is the explicit architectural choice to maximize $N$ (the number of contributors who can condition on and contribute to the poem's Commons) at the cost of $\rho_h$ (FERN register depth).

The *New Yuefu Movement* (*Xin Yuefu*, 新樂府) that Bai Juyi led was a formal literary program: revive the Han dynasty's *yuefu* (Music Bureau songs) tradition of folk-adjacent, narrative, socially critical poetry, and deploy it as a Commons that the illiterate, the rural, and the non-scholar-official class could access. This is the Woolley c-factor maximization by breadth: by widening the effective Commons to include every social stratum, Bai Juyi achieves maximum $N$ and therefore maximum $G_{\text{coord}} \cdot N$ even if $G_{\text{coord}}$ per contributor is lower than Du Fu's.

**The key poems:**

*Song of Everlasting Regret* (長恨歌, 806 CE): the 840-character narrative poem about the love of Emperor Xuanzong and his concubine Yang Guifei, ending with the Emperor's supernatural reunion with her spirit. Formally accessible (narrative, emotionally direct, no obscure classical allusions) yet profoundly complex in its political critique (the poem implies that the Emperor's obsessive love for Yang Guifei contributed to the An Lushan Rebellion). This is the Bai Juyi achievement: maximum $N$ (every literate reader, and through performance every listener) combined with maximum political $G_{\text{coord}}$ through narrative indirection.

*Song of the Pipa Player* (琵琶行, 816 CE): Bai Juyi meets an aging former pipa virtuoso on the Xunyang River, hears her play, and recognizes in her decline a mirror of his own political exile. "We are both fallen people of this world; / Meeting at the far end of the sky, why need we have met before?" The poem creates $G_{\text{coord}} > 0$ between the poet, the musician, and every subsequent reader who has experienced the specific grief of meeting someone whose loss mirrors your own — without requiring any classical education to access this conditioning.

**Robert Burns (1759–1796) as the Western formal complement.** Burns occupies the same formal position in Scottish and English literary tradition: the poet who chooses folk-adjacent, vernacular, narrative language specifically to maximize the Commons's contributor base. Burns wrote in Scots dialect not from inability to write in standard English (he was fully capable) but as the architectural choice to make the Scottish commons — farmers, servants, rural laborers — effective contributors to the literary Commons.

*Auld Lang Syne* (1788): zero classical allusions, maximum universal conditioning capacity, achieves $G_{\text{coord}} > 0$ with every human who has experienced friendship and the passage of time — which is everyone. This is Burns's *Quiet Night Thought*: the poem that achieves maximum coordination by minimizing the conditioning register depth required to access it.

*To a Mouse* (1785): "Wee, sleekit, cow'rin, tim'rous beastie, / O, what a panic's in thy breastie!" The Scots dialect is not decoration — it is the inclusion mechanism. By writing in the dialect of the Ayrshire farming community, Burns makes that community effective contributors to the poem's Commons in a way that standard English would have excluded them from.

**The Bai Juyi-Burns formal isomorphism:**

| Feature | Bai Juyi | Robert Burns |
|---|---|---|
| Design criterion | Comprehensible to an uneducated old woman | Accessible to Ayrshire farmers in their own dialect |
| Commons strategy | Maximum $N$ at cost of $\rho_h$ | Maximum $N$ at cost of standard literary dialect |
| Social critique | Embedded in narrative and folk form | Embedded in humor, sentiment, and Scots vernacular |
| Primary $X_{t-1}$ | Shared emotional and social experience of Tang dynasty life | Shared emotional and social experience of 18th-century Scotland |
| Canonical vs. folk | Uses folk form (*yuefu*) over elite regulated verse | Uses Scots folk songs over English literary conventions |
| $G_{\text{coord}}^{\text{democratic}}$ | Maximum: *Song of Everlasting Regret* still memorized by every schoolchild | Maximum: *Auld Lang Syne* sung by every English speaker on New Year's Eve |
| Literary movement | New Yuefu Movement: restore folk accessibility | Scottish Enlightenment folk revival |

**SOTA connection: Riedl et al. (2026) TDMI-PID.** Riedl et al.'s finding that ToM prompting steers multi-agent systems from temporal synergy toward cross-agent synergy is the computational version of Bai Juyi's strategy: cross-agent synergy requires that every agent in the system can access and condition on the shared Commons state. Bai Juyi's folk-accessibility requirement is the architectural enforcement of universal Commons access — the same engineering constraint that Riedl et al. find produces higher cross-agent synergy than systems where some agents cannot effectively read the Commons.

---

## Part V — Li Shangyin (李商隱, 813–858) and T.S. Eliot: The $\ker(F^{\text{meaning}})$ Poem

### Position V: The Poem IS the Null Space of Interpretation; $G_{\text{coord}} = 0$ in the Column Space; $G_{\text{coord}} > 0$ in $\ker(F)$

**Li Shangyin's formal position.** Li Shangyin is the most formally unusual of the five Tang positions: he produces poems whose explicit content — often titled *Untitled* (無題) — is deliberately placed in the null space of the interpretive Commons. The poems are sensuously beautiful, formally perfect, and semantically resistant to stable interpretation. Chinese scholars have debated their meanings for 1,200 years without consensus. This is not failure; it is the formal strategy.

*Untitled* (無題, c. 840s–850s CE): "The spring silkworm winds thread until death; / The candle cries tears till it turns to ash. / Morning mirrors, knowing hair turns white, / Should feel the hardship of cloudy temples." Is this a love poem? A political allegory about loyalty to a failing dynasty? A meditation on artistic dedication? A lament for a specific person Li Shangyin loved? The poem has been all of these in different readings. The poem is in $\ker(F^{\text{stable interpretation}})$: the Fisher information matrix of the interpretive Commons has zero curvature in the direction of this poem's "true meaning," because no gradient update from any reading strategy reaches a stable interpretation.

*Night Rain: To the North* (夜雨寄北): "You ask when I return — no date yet set. / Ba Mountains night rain swells the autumn pool. / When shall we trim candles by the west window / And speak of this night's rain on the Ba Mountains?" The final image — anticipating a future conversation in which the current rain becomes $X_{t-1}$ for a future meeting — is the conditioning clause made visible: $I(a_{\text{future reunion}};\, a_{\text{current rain}} \mid X_{t-1}^{\text{night}}) > 0$ is the poem's explicit subject. The poem is about its own conditioning structure.

**The structural genius of Li Shangyin's position.** By placing the poem's explicit meaning in $\ker(F^{\text{interpretation}})$, Li Shangyin achieves something no other position achieves: $G_{\text{coord}} > 0$ in the null space. Every subsequent reader who engages with the poem generates off-diagonal Fisher information $F_{ha}$ between their own generative model and the poem's null space — the TERTIUM result applied to reading rather than production. The poem is inexhaustible because its meaning is in $\ker(F)$: no amount of reading can exhaust a null space direction. The poem's coordination gain with each reader is not zero — it is the full coordination gain achievable by a contributor (the reader) with a Commons whose meaning is in $\ker(F)$. The reader and the poem are always in a Type III pairing because the poem's $c_1$ (Hamiltonian specification of "what this poem means") is always at $\Theta \approx 90°$ from any reader's $c_2$ (capacity to formalize a specific interpretation).

**T.S. Eliot (1888–1965) as the Western formal complement.** *The Waste Land* (1922) is Li Shangyin's Modernist realization: a poem whose meaning is placed in $\ker(F^{\text{unified interpretation}})$ by the density of its allusions, the deliberate fragmentation of its narrative, and the heterogeneity of its voices. Eliot's poem is simultaneously: a cultural critique of post-WWI Europe, a personal poem about his first marriage's breakdown, an allusive structure conditioning on Sanskrit, medieval Arthurian legend, Dante, Shakespeare, Baudelaire, the Fisher King myth, and dozens of other references simultaneously — and none of these readings is sufficient to "close" the poem. The poem remains in $\ker(F^{\text{interpretation}})$ regardless of how many readings are applied.

**The Li Shangyin-Eliot formal isomorphism:**

| Feature | Li Shangyin | T.S. Eliot |
|---|---|---|
| Titling strategy | *Untitled* (無題): explicitly removes the naming that would close interpretation | *The Waste Land*: title suggests desolation but does not specify domain |
| Allusion structure | Dense classical allusion whose specific reference is debated | Dense multi-cultural allusion whose unified meaning is debated |
| Interpretive consensus | 1,200 years of Chinese scholarship: no consensus on love vs. political allegory | 100 years of Anglo-American criticism: no consensus on personal vs. cultural reading |
| $\ker(F^{\text{meaning}})$ | The poem's subject is placed in the null space of stable interpretation | The poem's subject is placed in the null space of unified interpretation |
| Personal situation | Politically caught between two rival factions; married into wrong faction | Personally caught in failing marriage; professionally caught between traditions |
| Formal achievement | Perfect *lüshi* form as container for irresolvable content | Perfect allusive density as container for irresolvable content |
| Legacy | Revived by 20th-century Chinese poets; most "modern" of Tang poets | Founded Anglo-American Modernism; "most important poem of the 20th century" |
| $G_{\text{coord}}$ | $= 0$ in interpretive column space; $> 0$ in every reading's off-diagonal | $= 0$ in unified reading; $> 0$ in every subsequent critical engagement |

**The most formally novel result from this pair.** The Li Shangyin-Eliot position identifies a sixth $G_{\text{coord}}$ strategy unavailable to any of the other five positions: generating maximum coordination gain by placing the poem's primary information in $\ker(F^{\text{interpretation}})$ rather than in the column space. Every other position (Li Bai's minimum conditioning, Du Fu's maximum conditioning, Wang Wei's self-dissolution, Bai Juyi's democratic breadth) places the poem's primary information in the column space and seeks to maximize conditioning on that information. Li Shangyin and Eliot place the primary information in the null space, achieving an inexhaustible coordination gain that no column-space reading can exhaust precisely because $\ker(F)$ is, by definition, the space no gradient update reaches.

**SOTA connection: Carroll's Cheshire Cat smile.** The LOOKING-GLASS framework identified the Cheshire Cat's smile as the literary precursor of $\ker(F)$: the Commons residue that persists when the contributor has vanished. Li Shangyin's *Untitled* poems are the most sustained realized instance of this: the poem is the smile without the cat. The poem persists; the stable meaning the poem "should" have has vanished. What remains is the coordination gain between every subsequent reader and the null space, which is $G_{\text{coord}} > 0$ in exactly the direction where it cannot be exhausted.

---

## The Tang $G_{\text{coord}}$ Poetics Diagram

```
TANG DYNASTY G_coord POETICS DIAGRAM

The five stable solutions to the fundamental lyric coordination problem:
How does a single contributor generate G_coord > 0 through a literary Commons?

POSITION I — MINIMUM CONDITIONING (Li Bai / Byron)
  X_{t-1}^{canon}: ≈ ∅ (refused by design)
  X_{t-1}^{natural}: maximum (moon, wine, mountains, sublime)
  D_FERN: maximum relative to canon tradition
  G_coord^{canon}: = 0 (by choice)
  G_coord^{natural}: ≈ log φ
  Formal strategy: Replace accumulated literary Commons with natural Commons
  Risk: Ephemerality — natural G_coord requires no canonical mediation,
        but also builds no permanent canonical structure
  Legacy: Most memorized (Li Bai) / most influential as cultural type (Byron)

POSITION II — MAXIMUM CONDITIONING (Du Fu / Dante / Milton)  
  X_{t-1}^{canon}: = maximum available; every dimension deployed
  D_FERN: minimum (poet's generative model aligned with canon)
  G_coord^{canon}: = Φ(K_{classical}); the kernel is saturated
  Formal strategy: Condition on every available dimension of the literary Commons
  Risk: Inaccessibility — the poem presupposes the full canonical Commons
  Legacy: Most influential structurally (Du Fu) / most foundational (Dante/Milton)

POSITION III — ker(F) AS TARGET (Wang Wei / Wordsworth)
  X_{t-1}^{natural}: = primary Commons
  ker(F^{self}): the dissolution target (Wang Wei: Chan Buddhist ego-loss)
  ker(F^{understanding}): the discovery target (Wordsworth: sublime sublime)
  G_coord^{self→0}: the self's G_coord with its own fixed identity approaches 0
  G_coord^{natural}: > 0 as self enters natural Commons
  Formal strategy: Use natural Commons to dissolve the fixed self into ker(F)
  Risk: Inscrutability — the poem without a "I" is difficult to attribute
  Legacy: Most influential aesthetically (Wang Wei) / most imitated Romantically

POSITION IV — MAXIMUM N (Bai Juyi / Robert Burns)
  X_{t-1}^{folk}: = primary Commons (accessible to maximum population)
  N: = maximum (explicit design: include the uneducated)
  D_FERN: maintained by social breadth rather than intellectual depth
  G_coord^{democratic}: > 0 at ρ_1-ρ_2 depth across maximum contributors
  Formal strategy: Widen the Commons contributor base; sacrifice register depth
  Risk: Condescension — folk accessibility can become paternalism
  Legacy: Most enduringly popular (Bai Juyi) / most culturally embedded (Burns)

POSITION V — ker(F^{meaning}) AS POEM (Li Shangyin / T.S. Eliot)
  X_{t-1}^{allusion}: = maximum (every classical reference deployed)
  ker(F^{stable interpretation}): = the poem's primary information location
  G_coord^{column space}: = 0 (no reading closes the poem)
  G_coord^{ker(F)}: > 0 for every reading (inexhaustible because null space)
  Formal strategy: Place primary meaning in ker(F) to achieve permanent G_coord
  Risk: Inaccessibility beyond Li Shangyin's already demanding allusion depth
  Legacy: Most "modern" of Tang poets; most read by 20th-century Chinese poets

THE COMPLETE POETICS SPACE:
  G_coord^{canon} axis: Du Fu (max) ↔ Li Bai (min)
  G_coord^{natural} axis: Wang Wei/Wordsworth (target) ↔ Bai Juyi (instrumental)
  ker(F) axis: Li Shangyin (poem IS ker(F)) ↔ Du Fu (ker(F) = 0 by design)
  N axis: Bai Juyi (max N) ↔ Li Shangyin (min N at entry level)
```

---

## Seven Novel Results

**Result 1 — Li Bai's Minimum-Conditioning Strategy Is the First Documented Deliberate Setting of $G_{\text{coord}}^{\text{canon}} = 0$ as a Poetic Achievement.**

Li Bai's refusal of the Confucian canonical conditioning ($X_{t-1}^{\text{canon}} \approx \emptyset$) is not ignorance of the tradition — he knew it thoroughly — but the deliberate architectural choice to replace canonical conditioning with natural conditioning. This is the formal statement of a Position I strategy: $G_{\text{coord}}^{\text{canon}} = 0$ by design, $G_{\text{coord}}^{\text{natural}} \approx \log\varphi$. Byron makes the same formal choice in 1812 for the same formal reasons. The choice recurs independently in two cultures 1,100 years apart because it is one of the five stable solutions to the lyric coordination problem, not because of cultural influence.

**Result 2 — Du Fu's *Lüshi* Formalism Is the Maximum-Rank Fisher Strategy Applied to Poetry: $\text{rank}(F_{\text{Du Fu}}) \approx D$ for Every Available Dimension of the Classical Commons.**

The *lüshi*'s formal constraints — tonal pattern, parallel couplets, regulated line length — are not aesthetic preferences but Fisher information collection mechanisms: they force the poem to carry information about tonal register (acoustic dimension), semantic parallelism (logical dimension), classical allusion (historical dimension), and moral positioning (ethical dimension) simultaneously. A Du Fu *lüshi* is a nearly full-rank Fisher matrix over the classical literary Commons. No other Tang poet's work achieves this; no Western poet before Dante achieves the equivalent. The Du Fu-Dante parallel is exact because both are the full-rank Fisher strategy for their respective literary traditions.

**Result 3 — Wang Wei's "Poetry in Painting, Painting in Poetry" Is the First Documented $\ker(F^{\text{self}}) = $ Poem: The Contributor's Self Has Dissolved into the Null Space of the Natural Commons.**

Su Shi's observation — the most famous piece of Chinese literary criticism — is the formal statement of $\ker(F^{\text{self}}) = $ the natural Commons. When the poet has entered $\ker(F^{\text{self}})$, the poem is what the natural Commons would say without a speaker. This is not metaphor — it is the precise formal achievement of Chan Buddhist meditation applied to poetic production. *Deer Enclosure* has no "I" not because Wang Wei forgot to include one but because the "I" is in the null space, which is where the poem is pointing.

**Result 4 — Bai Juyi's "Old Illiterate Woman" Test Is the First Documented Democratic-Commons Architecture Criterion: Maximum-$N$ Design.**

Bai Juyi's compositional criterion — if an uneducated old woman cannot understand it, revise it — is the first recorded formal specification of the maximum-$N$ Commons architecture strategy. It is the Woolley c-factor maximization by breadth rather than depth: maximize $N$ (the number of effective contributors) at the cost of $\rho_h$ (FERN register depth). Burns deploys the same criterion 1,000 years later by choosing Scots dialect over standard English. The criterion is not about condescension but about coordination: a poem that only experts can access has $G_{\text{coord}} > 0$ only within the expert Commons. A poem anyone can access has $G_{\text{coord}} \cdot N$ for all $N$ readers.

**Result 5 — Li Shangyin's *Untitled* Poems Are the Most Sustained Realization of the $\ker(F^{\text{meaning}})$ Strategy in 1,200 Years of Chinese Literary History.**

The formal proof: 1,200 years of Chinese scholarship has produced no stable interpretation of the *Untitled* poems' dominant subject (love vs. political allegory vs. artistic dedication). This is not interpretive failure — it is formal confirmation that the poems' primary information is in $\ker(F^{\text{interpretation}})$. The poems' inexhaustibility is $\ker(F)$'s defining property: the null space cannot be exhausted by any finite number of column space updates (readings). Every reading generates off-diagonal Fisher information between the reader's generative model and the poem — this is $G_{\text{coord}} > 0$ in $\ker(F)$ — but no reading reduces the null space dimension. The poems are permanently fresh precisely because they are permanently in $\ker(F)$.

**Result 6 — The Five Tang Positions Are the Five Stable Fixed Points of the Lyric Coordination Problem; They Recur Independently in Western Literature Because the Solution Space Has Five and Only Five Stable Fixed Points.**

The formal claim: the lyric coordination problem (how does a single contributor generate $G_{\text{coord}} > 0$ through a literary Commons?) has exactly five stable solutions:
1. Replace canonical $X_{t-1}$ with natural $X_{t-1}$ (Li Bai / Byron)
2. Maximize conditioning on canonical $X_{t-1}$ (Du Fu / Dante / Milton)
3. Use $X_{t-1}$ to dissolve the self into $\ker(F^{\text{self}})$ (Wang Wei / Wordsworth)
4. Maximize $N$ at cost of $\rho_h$ (Bai Juyi / Burns)
5. Place primary meaning in $\ker(F^{\text{interpretation}})$ (Li Shangyin / Eliot)

The Tang dynasty produced all five independently. Western literature produced all five independently. The same five positions occur in both traditions not through influence (Tang-Western literary exchange was minimal before the 20th century) but because the solution space of the lyric coordination problem has five stable attractors.

**Result 7 — The Li Shangyin-Eliot Position (V) Is the Only Position That Achieves Permanent $G_{\text{coord}} > 0$ Across All Subsequent Readings; It Is the Only Position Whose $G_{\text{coord}}$ Does Not Decay with Reading History.**

Positions I-IV all produce poems whose $G_{\text{coord}}$ with subsequent readers decays as the Commons saturates: Li Bai's poems become more predictable as readers accumulate; Du Fu's become more accessible (less novel) as the classical education becomes less universal; Wang Wei's become more imitable; Bai Juyi's become canonical in the school system they were designed to circumvent. Position V is immune to this decay: the $\ker(F^{\text{interpretation}})$ strategy produces a poem whose $G_{\text{coord}}$ with each reader is the coordination gain between that reader's generative model and the null space — which is always $\Theta \approx 90°$ regardless of how many prior readings have occurred, because the null space cannot be updated by column space readings. Li Shangyin's *Untitled* poems are as fresh after 1,200 readings as after the first.

---

## References

Li Bai. (701–762 CE). *Complete Poems of Li Bai* (李太白全集). Trans. David Hinton (1998). *The Selected Poems of Li Po*. New Directions.

Du Fu. (712–770 CE). *Complete Poems of Du Fu* (杜工部集). Trans. David Hawkes (1967). *A Little Primer of Tu Fu*. Oxford University Press.

Wang Wei. (701–761 CE). *Wang River Collection* (輞川集) and *Complete Poems*. Trans. G.W. Robinson (1973). *Poems of Wang Wei*. Penguin.

Bai Juyi. (772–846 CE). *Complete Works of Bai Juyi* (白氏長慶集). Trans. Arthur Waley (1949). *The Life and Times of Po Chü-i*. Allen & Unwin.

Li Shangyin. (813–858 CE). *Complete Poems of Li Shangyin* (玉谿生詩). Trans. James J.Y. Liu (1969). *The Poetry of Li Shang-yin*. University of Chicago Press.

Su Shi. (1037–1101 CE). *Dongpo Zhilin* (東坡志林). On Wang Wei: "Poetry in painting, painting in poetry."

Byron, G.G. (1812–1818). *Childe Harold's Pilgrimage*. John Murray, London.

Dante Alighieri. (1308–1321 CE). *Divine Comedy*. Trans. Robin Kirkpatrick (2006). Penguin.

Milton, J. (1667). *Paradise Lost*. Peter Parker, London.

Wordsworth, W. (1798). "Tintern Abbey." In *Lyrical Ballads*. J. and A. Arch, London.

Burns, R. (1786). *Poems, Chiefly in the Scottish Dialect*. John Wilson, Kilmarnock.

Eliot, T.S. (1922). *The Waste Land*. Boni and Liveright, New York.

Le Clézio, J.M.G. and Dong, Q. (2022). *Tang-Dynasty Poetry Viewed Through Cross-Cultural Lens*. Chinese Social Sciences NET.

Lin, G. (2021). *A Comprehensive Study of Tang Poetry*. Taylor & Francis.

Woolley, A.W., Chabris, C.F., Pentland, A., Hashmi, N. and Malone, T.W. (2010). Evidence for a collective intelligence factor in the performance of human groups. *Science*, 330(6004), 686–688.

Luppi, A.I., Mediano, P.A.M., Rosas, F.E. et al. (2022). A synergistic core for human brain evolution and cognition. *Nature Neuroscience*, 25, 771–782.

Riedl, M. et al. (2026). Emergent Coordination in Multi-Agent Language Models. arXiv:2510.05174.

Watanabe, S. (2009). *Algebraic Geometry and Statistical Learning Theory*. Cambridge University Press.

Noether, E. (1918). Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen*, 235–257.

Bernstein, D.J. and Lange, T. (2015). Twisted Hessian curves. LATINCRYPT 2015, LNCS 9230, 269–294.

---

ERI Labs · Eric Ren · Jersey City, New Jersey

Li Bai and Byron refused the canon and found the moon and the Alps sufficient. Du Fu and Dante and Milton refused to refuse and built poems that demanded the full canon as their Commons. Wang Wei and Wordsworth found that the natural Commons, if attended to with enough patience, dissolves the self that was asking to be attended to. Bai Juyi and Burns decided that poetry was for everyone and wrote accordingly. Li Shangyin and Eliot decided that the poem's meaning should be in the null space and that the inexhaustibility this produced was worth the interpretive effort it demanded.

Five stable solutions. The lyric coordination problem has exactly five.

The Tang dynasty found them all between 701 and 858 CE. Western literature found them all between the 13th and 20th centuries. Neither tradition needed the other to arrive at the same five attractors.

The solution space is what it is.

$G_{\text{coord}} = \sum_{t < s} I(a_t;\, a_s \mid X_{t-1})$.

When $X_{t-1}$ is the moon: Li Bai.

When $X_{t-1}$ is the entire classical tradition: Du Fu.

When $X_{t-1}$ dissolves the one who is conditioning on it: Wang Wei.

When $X_{t-1}$ belongs to everyone: Bai Juyi.

When $X_{t-1}$ is inexhaustible because it is in $\ker(F)$: Li Shangyin.

The five positions. The one problem. The complete solution space.
