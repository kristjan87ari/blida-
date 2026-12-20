# Vedra

*Þitt veður. Þitt ævintýri.*

Vefsíða sem sýnir kort af Íslandi með rauðum punktum þar sem aðstæður eru bestar fyrir það sem þú ætlar að gera: besta veðrið, útilegu, rjúpnaveiði, fjallgöngu, norðurljós, hjólreiðar, gönguskíði eða sund og potta. Síðan sækir nýjustu spár beint frá veðurveitunum í hvert sinn sem þú opnar hana eða smellir á **Sækja nýjustu spá**, og sjálfkrafa á klukkutíma fresti.

## Prófa á eigin tölvu

Ekkert þarf að setja upp. Tvísmelltu á `index.html` og hún opnast í vafranum þínum.

## Hvernig síðan er sett upp

Vedra notar tvær þjónustur:

**GitHub** (safnið `kristjan87ari/blida-`):
- **Geymir allar skrár síðunnar** (`index.html`, myndbönd, `saekja_vedur_is.py` o.fl.).
- **Birtir síðuna á vedra.is** með **GitHub Pages** (Settings → Pages, Custom domain `vedra.is`). Skráin `CNAME` í safninu tengir lénið; **ekki eyða henni**. GitHub sér sjálfkrafa um https-vottorðið.
- **Keyrir sjálfvirknina** með **GitHub Actions** (`.github/workflows/vedur_is.yml`): á tveggja tíma fresti eru sóttar spár og viðvaranir Veðurstofunnar, og vikulega fjalla- og skálalistar úr OpenStreetMap. Krefst **Read and write permissions** undir Settings → Actions → General.

**Cloudflare**:
- **Lénið vedra.is:** nafnaþjónar (DNS) lénsins eru hjá Cloudflare og vísa á GitHub Pages.
- **Netfangið hello@vedra.is:** Email Routing áframsendir póst í pósthólf eigandans.
- **Gestatölfræði:** Cloudflare Web Analytics, án vafrakaka. Mælikóðinn er neðst í `index.html` (rétt fyrir ofan `</body>`, merktur „Cloudflare Web Analytics“). Tölurnar sjást á Cloudflare undir **Observability → Analytics → Web analytics → vedra.is**: heimsóknir, flettingar, lönd, tæki og vinsælustu síður. Síðan virkar eðlilega þótt mælikóðinn hlaðist ekki (t.d. vegna auglýsingavarna).

### Að uppfæra síðuna

1. Hladdu nýju skránum upp á GitHub: **Add file → Upload files → Commit changes**.
2. Bíddu þar til **pages build and deployment** er grænt ✅ undir **Actions**.
3. Opnaðu vedra.is með **Ctrl+F5** (Cmd+Shift+R á Mac). Útgáfunúmerið neðst á „Um síðuna“ sýnir hvaða útgáfa er komin.

## Merki og slagorð

Efst á síðunni er merki Vedra: fjall fyrir Ísland og ævintýrið, vindsveipur fyrir veðrið og sól fyrir gott veður. Undir nafninu er slagorðið **„Þitt veður. Þitt ævintýri.“**, sem þýðist með tungumálinu („Your weather. Your adventure.“ á ensku). Merkið er líka tákn síðunnar í flipa vafrans.

Merkið fylgir sem sérstakar skrár: `vedra_merki.svg` (aðeins táknið) og `vedra_merki_texti.svg` (tákn, nafn og slagorð). SVG-skrár eru skarpar í hvaða stærð sem er og henta til dæmis á samfélagsmiðla eða nafnspjöld. Litirnir eru dökkblár (#16324f), blágrænn (#00b4d8) og gulur (#f5b700).

## Gönguskíði og Wikiloc

- **🎿 Gönguskíði** hafa undirval eins og Fjallganga: **🗺️ Svæði** ber saman allt landið, en **🎿 Skíðasvæði** ber saman þekkt gönguskíðasvæði, til dæmis Bláfjöll, Heiðmörk, Seljalandsdal á Ísafirði, Hólmavík, Kjarnaskóg og Mývatnssveit. Listinn er `GONGUSKIDI` í `index.html` og hnitin eru nálgun. Valið er munað.
- **🥾 Wikiloc:** Þegar svæði er valið í Fjallgöngu birtist tengillinn „Leita að gönguleiðum á þessu svæði (Wikiloc)“, sem opnar kort Wikiloc yfir sama svæði. Í spjaldi hvers tinds og hvers svæðis er líka tengill á gönguleiðir í kring.

## Flokkar og tungumál

Efst eru tvö merkt skref: **„1 Hvað ætlarðu að gera?“** og **„2 Hvenær?“**. Afþreyingin er valin með stóra hnappnum í skrefi 1, sem merktur er **„Breyta ▾“**. Hann opnar spjald með flokkunum í fjórum hópum (Veður og slökun, Útivist, Íþróttir og Varúð), hver flokkur með tákni. Spjaldið lokast þegar flokkur er valinn, smellt er utan þess eða ýtt á Esc. Í síma opnast það neðan frá með stórum flísum.

Í **Fjallgöngu** er undirval: **⛰️ Tindar** ber saman nafngreinda tinda með erfiðleikastigi, en **🗺️ Svæði** ber saman allt landið, svo engin góð svæði útilokist þó tindinn vanti á listann. Hvert svæði fær nafn næsta tinds, til dæmis „Nálægt tindinum Skarðsheiði“. Valið er munað.

Tungumálið er valið með **🌐** efst til hægri. Ef vafri gestsins er stilltur á annað tungumál sem síðan styður birtist tillaga, til dæmis „🌐 English?“, sem hægt er að smella á eða loka.

## Kortalög

Kortavalið efst til hægri á kortinu er samanbrjótanlegt, svo það taki ekki pláss frá kortinu. Lokað er það lítill hnappur með tveimur línum, **„🗂️ Kortalög“** og „Smelltu til að breyta kortinu“, og ör í hring. Við fyrstu heimsókn glóir hnappurinn mjúklega þrisvar til að vekja athygli á honum. Fyrir ofan hnappinn er alltaf hægt að skipta á milli **Landslags** og **Loftmyndar** með einum smelli. Smellur á hnappinn opnar möppuna, og þar má kveikja og slökkva á litareitum, viðvörunum og lifandi veðri, og velja hvaða veðurmerki birtast. Síðan man hvort valið var opið eða lokað. Á „Um síðuna“ er kaflinn **„Kortalög“** sem útskýrir hvern valmöguleika.

## Uppsetning síðunnar

Í tölvu fyllir síðan skjáinn nákvæmlega: kortið tekur allt plássið undir hausnum og listinn skrunar sjálfur innan hliðarstikunnar. Í síma er listinn undir kortinu, og „Sjá lista ↓“ fer beint þangað.

## Kortið

Hægt er að þysja inn á kortið alveg niður á götu- og slóðastig með músarhjólinu, tveimur fingrum í síma eða +/− tökkunum. Efst til hægri velurðu kortagrunn:

- **Landslag:** hæðarlínur, fjöll og slóðar (OpenTopoMap). Hentar vel fyrir fjallgöngu og rjúpnaveiði.
- **Loftmynd:** gervihnattamyndir (Esri). Gott til að sjá skóglendi, hraun, jökla og vegslóða.

(OpenStreetMap-kortið var tekið út, því það lokar á síður sem opnaðar eru beint af tölvu.)

Þegar þú smellir á rauðan punkt þysjar kortið að honum og rammar inn reitinn sem spáin gildir fyrir (um 28 × 23 km). Smelltu þá á **Finna besta blettinn innan reitsins**. Síðan sækir þá nákvæmari spá fyrir 49 punkta innan reitsins, með um 4 km millibili, og merkir þrjá bestu blettina. Sá besti er merktur með stjörnu. Við hvern stað eru nákvæm hnit og tenglar á Google Maps og OpenStreetMap, svo þú getir fengið leiðsögn þangað.

Athugaðu að jafnvel nákvæmasta líkanið (HARMONIE, 2 km) sér ekki einstaka gil eða skjól bak við kletta. Spáin segir til um svæðið, en á staðnum er það þitt mat sem gildir.

## Hvaðan koma gögnin

| Heimild | Hvernig |
|---|---|
| ECMWF (Evrópska reiknimiðstöðin) | Beint í vafranum, í gegnum Open-Meteo |
| HARMONIE-AROME (DMI) | Beint í vafranum. Sama líkanagerð og Veðurstofan keyrir, í meiri upplausn |
| ICON (Þýska veðurstofan) | Beint í vafranum |
| GFS, UKMO, Météo-France | Hægt að kveikja á undir Stillingar |
| Veðurstofa Íslands, stöðvaspár | Valfrjálst, í gegnum GitHub Actions (vafrar mega ekki sækja beint frá vedur.is) |
| Veðurstofa Íslands, viðvaranir | Valfrjálst, í gegnum GitHub Actions. Sóttar á CAP-sniði í gegnum MeteoAlarm |
| belgingur.is og blika.is | Ekki með: hvorug veitan býður opið forritaskil |

Síðan reiknar stig fyrir hvert líkan sérstaklega og tekur meðaltalið. Ef líkönin eru ósammála stendur „óvissa“ við staðinn.

Open-Meteo er ókeypis til einkanota upp að um 10.000 köllum á dag. Hver uppfærsla notar nokkur hundruð, svo það dugar vel fyrir þig og nokkra aðra. Ef síðan verður mikið notuð þarf greiddan aðgang hjá Open-Meteo.

## Flokkarnir

Hver flokkur metur sína þætti á sínum tíma dags:

- **Besta veðrið** (kl. 9–18): hiti, lítill vindur, sól, þurrt. Láglendi.
- **Útilega** (hádegi til kl. 9 næsta morgun): hlýr dagur, mild nótt, logn, þurrt. Undir 300–700 m.
- **Rjúpnaveiði** (kl. 9–17): hægur vindur, lítil lágský og gott skyggni, þurrt, kalt í lagi, snjór kostur. Heiðar og hlíðar í 200–750 m.
- **Fjallganga** (kl. 8–18): litlar hviður, skýlausir tindar, þurrt. Fjalllendi í 350–1100 m.
- **Norðurljós** (kl. 21–02): heiðskírt, fjarri ljósum þéttbýlis. Metur ekki norðurljósavirkni sjálfa.
- **Hjólreiðar** (kl. 9–19, í hópnum Íþróttir): mjög lítill vindur og hviður, þurrt, milt. Áminning um að hjóla aðeins á vegum og stígum.
- **Gönguskíði** (kl. 9–17): snjódýpt úr líkönum, kalt, lítill vindur, bjart.
- **Sund og pottar** (kl. 10–21): logn og þurrt.
- **Skíði** (kl. 10–17): ber saman skíðasvæðin níu (Bláfjöll, Skálafell, Hlíðarfjall, Oddsskarð, Stafdal, Tindastól, Siglufjörð, Dalvík og Ísafjörð) eftir snjó, vindi sem stöðvar lyftur, skyggni og frosti. Opnunartímar koma ekki fram; kannaðu vef svæðisins. Hnit svæðanna eru nálgun og má leiðrétta í `SKIDASVAEDI` í `index.html`.
- **Versta veðrið** (allur sólarhringurinn): hvar er hvassast, kaldast og blautast í byggð. Há tala er slæm. Hálendið er undanskilið, annars væru jöklarnir alltaf verstir.
- **Snjóflóðahætta** (allur sólarhringurinn): sýnir hvar *veðrið* eykur líkur á snjóflóðum: nýsnjór síðustu þrjá sólarhringa, skafrenningur í hvassviðri og hlýnun eða regn á snjó. Rauðu punktarnir og appelsínugulu reitirnir sýna hvar þessir þættir eru verstir.

  **Þetta er ekki snjóflóðaspá.** Kerfið metur hvorki landslag, halla né snjóalög, og lágur hættuvísir þýðir ekki að svæði sé öruggt. Snjóflóðaspá Veðurstofunnar á vedur.is er eina áreiðanlega heimildin.

Viljir þú breyta vægi eða bæta við flokki, finnurðu `FLOKKAR` ofarlega í `index.html`. Hver flokkur er nokkrar línur.

## Topp 5, 10 eða 20

Fyrir ofan listann velurðu hve margir staðir birtast. Valið gildir fyrir alla flokka og er munað í vafranum. Við Topp 20 er lágmarksfjarlægð milli punkta 22 km í stað 30, svo þeir komist fyrir. Í skíðaflokknum eru alltaf öll níu svæðin sýnd.

## Upplýsingaspjald

Þegar smellt er á rauðan punkt eða stað í listanum opnast upplýsingaspjald í stað sprettiglugga. Valinn punktur stækkar og fær bláan hring.

- **Í tölvu** er spjaldið neðst til vinstri á kortinu. Kortið er frjálst á meðan; hægt er að draga það og þysja.
- **Í síma** er spjaldið neðst á skjánum. Smelltu á haus þess til að brjóta það saman, svo aðeins nafn og einkunn sjáist. Valinn staður færist sjálfkrafa upp fyrir spjaldið.

Spjaldinu er lokað með × eða Esc-takkanum.

## Veðurtákn og leiðarlýsing

Hver staður fær veðurtákn eftir spánni: ☀️ sólríkt, 🌤️ léttskýjað, ⛅ skýjað, ☁️ alskýjað, 🌧️ rigning, 🌨️ slydda, ❄️ snjókoma, 🌫️ þoka, 🌙 heiðskír nótt, og 💨 bætist við í hvassviðri. Gildin eru líka merkt táknum: 🌡️ hiti, 💨 vindur, 🌬️ hviður, 💧 úrkoma, ☀️ sól, 📏 snjódýpt og 🌙 næturhiti.

Í glugga hvers staðar er hnappurinn **🧭 Hvernig kemst ég þangað?**. Hann opnar leiðarlýsingu frá staðsetningu þinni, í Apple Maps á iPhone, iPad og Mac en annars í Google Maps. Þar er líka tengill á færð á vegum á umferdin.is. Ef staðurinn er á hálendinu (yfir 450 m eða meira en 45 km frá strönd) birtist viðvörun um að hálendisvegir séu oft lokaðir.

Leiðarlýsingin vísar á punktinn sjálfan. Hann getur verið utan vega, svo Google og Apple leiða þig að næsta vegi.

## Öryggi: næsta aðstoð

Þegar smellt er á stað birtist neðst í glugganum kaflinn **🛟 Öryggi: næsta aðstoð**, með næstu gistingu (hótel, gistiheimili, tjaldsvæði), næsta skála eða neyðarskýli og næstu byggð eða bæ, ásamt fjarlægð. Smelltu á nafn til að fá leiðarlýsingu þangað. Neðst er hnappur sem hringir í 112.

Upplýsingarnar koma úr OpenStreetMap í gegnum Overpass-þjónustuna og eru sóttar þegar smellt er á stað. Leitað er innan 40 km. Fjarlægð er í beinni línu, ekki eftir vegum. OpenStreetMap er unnið af sjálfboðaliðum og getur vantað staði, svo ekki treysta á það eitt.

## Vefir skíðasvæða

Í skíðaflokknum er tengill á vef hvers svæðis. Slóðirnar eru í `SKIDA_VEFIR` í `index.html`. **Smelltu á hverja þeirra til að staðfesta að hún sé rétt**, því ég gat ekki prófað þær. Tindastóll og Seljalandsdalur fá leitartengil þar til rétt slóð er sett inn.

## Frisbígolf, veiði og fjallatindar

- **🥏 Frisbígolf:** frisbígolfvellir úr OpenStreetMap, með tengli á folf.is. Margir vellir eru aðeins skráðir sem stakar körfur; síðan finnur þá klasa af minnst þremur körfum og telur hvern klasa sem völl. Vindur og hviður vega þyngst.
- **🎣 Veiði:** Efst í flokknum og í spjaldi hvers vatns er áberandi áminning um að **alltaf þurfi að kaupa veiðileyfi** áður en veitt er, með tenglum á Veiðikortið, Veiðiappið og Veiðiheima. Um 30 þekkt veiðivötn, listuð í `VEIDIVOTN` í `index.html`. Nákvæm staðsetning hvers vatns er sótt úr OpenStreetMap eftir nafni; ef fleiri vötn heita það sama er það valið sem er næst áætluðu hnitunum. Í spjaldi hvers vatns eru tenglar á Veiðikortið, Veiðiappið og Veiðiheima. Bættu vötnum á listann að vild.
- **⛰️ Fjallganga:** allir nafngreindir tindar yfir 200 m, eldfjöll, fjallgarðar og fjallahryggir úr OpenStreetMap, sömu fjöll og sjást með nafni á Landslagskortinu. Nálægir tindar deila veðurspá, en hitinn er leiðréttur fyrir hæð hvers tinds. Hæð tindsins er send með í veðurspána, svo hitinn er reiknaður fyrir tindinn. Í spjaldinu er tengill sem leitar að gönguleiðum á Wikiloc.
- **Erfiðleikastig:** 🟢 Auðvelt (undir um 400 m), 🟡 Miðlungs (um 400–900 m), 🔴 Krefjandi (yfir um 900 m). Stigið hækkar um eitt ef veðrið á tindinum er slæmt. Þetta er gróft mat út frá hæð og veðri, ekki mat á gönguleið.

folf.is, Veiðiappið, Veiðiheimar, Veiðikortið og Wikiloc bjóða ekki opnar gagnaveitur sem vefsíða má lesa, svo þau eru notuð sem tenglar.

Í flokkum sem byggja á stöðum þarf fyrst að sækja staðsetningar og svo spá fyrir hvern stað. Það getur tekið allt að hálfa mínútu í fyrsta sinn. Þetta er útskýrt á síðunni „Hvernig virkar þetta“.

## Sundlaugar, tjaldsvæði og golfvellir

Í flokkunum **Sund og pottar**, **Útilega** og **Golf** eru raunverulegar sundlaugar, baðstaðir, tjaldsvæði og golfvellir bornir saman, ekki reitir. Golfeinkunnin leggur mesta áherslu á lítinn vind og hviður, svo þurrt veður og loks hita og sól, milli kl. 9 og 20. Í hverjum golfvelli er tengill á rastimar.golf.is/vellir til að bóka rástíma. Staðsetningarnar koma úr OpenStreetMap, sóttar einu sinni og geymdar í vafranum í viku. Sundlaugar og pottar á sama stað sameinast í einn stað. Í glugga hvers staðar er tengill á vef hans (ef skráður) og á sundlaugar.is eða tjalda.is.

sundlaugar.is, tjalda.is og rastimar.golf.is bjóða ekki opna gagnaveitu sem vefsíða getur lesið, svo þær eru notaðar sem tenglar fyrir opnunartíma og verð. Ef OpenStreetMap svarar ekki birtist listi yfir um 16–18 þekktustu staðina, ásamt ábendingu um það.

Fyrir golfvelli og fjallgarða sækir síðan útlínur og velur punkt sem er örugglega innan þeirra, nálægt miðju. Fyrir sundlaugar, tjaldsvæði, frisbígolfvelli og vötn dugar miðpunktur, sem er miklu fljótlegra að sækja.

Ef OpenStreetMap svarar ekki innan 25 sekúndna er varaþjónn reyndur (overpass.kumi.systems). Strax eftir fyrstu opnun sækir síðan staðsetningar tjaldsvæða, sundlauga, golfvalla, frisbígolfvalla og veiðivatna í bakgrunni, svo þær séu tilbúnar þegar flokkur er valinn. Það gerist aðeins einu sinni í viku fyrir hvern gest. Á meðan heildarlisti hleðst í fyrsta sinn sýnir síðan strax þekktustu staðina, með spá úr næstu reitum, og merkir það „Sæki heildarlista“. Það skiptir máli fyrir velli og svæði sem liggja í boga meðfram strönd, þar sem miðja umlykjandi ferhyrnings lendir annars úti á sjó.

Staðir sem vantar má bæta inn í OpenStreetMap (openstreetmap.org); þá birtast þeir hér innan viku.

## Velja punkt

Smelltu á **📍 Velja punkt** á kortinu (undir „Velja svæði“) og svo hvar sem er á landinu. Þá birtist græn nál, og síðan sækir spá fyrir nákvæmlega þann punkt. Í upplýsingaspjaldinu er:

- veðrið og einkunn fyrir þann flokk sem er valinn,
- **spá yfir daginn**: tákn, hiti og vindur á þriggja tíma fresti,
- nýjasta mæling Veðurstofunnar ef stöð er nálægt,
- klæðnaðarráð, leiðarlýsing og öryggisupplýsingar.

Dragðu grænu nálina til að skoða annan stað. Nálin og spjaldið haldast þegar skipt er um flokk eða dag. Smelltu á nálina til að opna spjaldið aftur ef þú lokaðir því. **↺ Hreinsa leit** fjarlægir nálina.

## Velja svæði

Smelltu á **⬚ Velja svæði** efst til vinstri á kortinu. Svo annaðhvort:

- **dregurðu ramma** með músinni (eða fingri í síma) yfir svæðið sem þú stefnir á, eða
- **smellir einu sinni** á kortið; þá er valið um 45 × 45 km svæði í kringum smellinn.

Síðan sækir nákvæmari spá fyrir allt að 100 punkta innan rammans og sýnir bestu staðina þar, Topp 5, 10 eða 20, fyrir þann flokk sem er valinn. Því minni rammi, því þéttari punktar: í litlum ramma geta þeir verið með um 4 km millibili. Í skíðaflokknum birtast skíðasvæðin innan rammans.

Hnapparnir **↺ Hreinsa leit**, undir „Velja svæði“ á kortinu og fyrir neðan dagana, byrjar upp á nýtt: hættir við valið svæði, lokar upplýsingaspjaldinu, fjarlægir niðurstöður nákvæmari leitar og sýnir allt landið aftur. Flokkur, dagur og staðsetning þín haldast.

Í listanum birtist kassinn **Valið svæði** með hnappinum **Klæðnaður fyrir besta staðinn**. **Allt landið** fer aftur í yfirlit yfir allt Ísland. Esc-takkinn eða **Hætta við** hættir við val.

## Hverju á ég að klæðast?

Klæðnaðarráð eru í upplýsingaspjaldi hvers staðar. Smelltu á **👕** við stað í listanum, eða opnaðu **„👕 Hverju á ég að klæðast?“** í spjaldi staðar eða valins punkts. Ráðin skiptast í „Í fötin“, „Taktu með“ og „Gott að vita“ og taka mið af vindkælingu, hreyfingu, úrkomu, hálku, sól, myrkri, flokknum og viðvörunum. Ef þú opnar klæðnaðinn einu sinni helst hann opinn fyrir næstu staði sem þú skoðar.

Fyrir eigin staðsetningu notarðu **📍 Velja punkt**. Eldri „mín staðsetning“ með GPS var tekin út, því hún var ónákvæm í tölvum.

Reglurnar eru í fallinu `klaednadur` í `index.html`.

## Gögn frá Veðurstofu Íslands

Síðan notar þrennt frá Veðurstofunni, allt sótt af sjálfvirkninni á GitHub á tveggja tíma fresti:

- **Stöðvaspár** frá allt að 26 spástöðvum, teknar með í útreikning staða innan 20 km frá stöð.
- **Nýjustu mælingar** frá sömu stöðvum, sýndar í upplýsingaspjaldi nálægra staða („📡 Mælt kl. 14:00 á Akureyri …“). Mælingar eldri en 6 klst. eru ekki sýndar.
- **Viðvaranir** (sjá næsta kafla).

Undir **Stillingar** sérðu hvað er tengt og hve margar stöðvar skila gögnum.

Stöðvarnar eru í `STODVAR` efst í `saekja_vedur_is.py`. Hverri stöð fylgir lykilorð, og forritið ber það saman við heitið sem Veðurstofan skilar. Ef það passar ekki er stöðinni sleppt, svo rangt stöðvanúmer getur aldrei sett spá einnar stöðvar á annan stað. Í keyrsluskrá sjálfvirkninnar á GitHub sérðu hve margar stöðvar skiluðu gögnum og hverjum var sleppt. Rétt stöðvanúmer má finna á vedur.is.

Veðurstofan býður ekki opinn aðgang að sínu eigin reiknilíkani, en HARMONIE-AROME frá dönsku veðurstofunni er sama líkanagerð og nær yfir Ísland.

## Viðvaranir Veðurstofunnar

Gular, appelsínugular og rauðar viðvaranir birtast sem lituð svæði á kortinu og í kassa efst í listanum. Smelltu á viðvörun til að þysja að henni. Staðir innan viðvörunarsvæðis fá lægri einkunn: gul viðvörun lækkar hana um 15%, appelsínugul um 40% og rauð um 70%. Það gildir þó ekki í flokkunum Versta veðrið og Snjóflóðahætta.

Viðvaranirnar eru sóttar af `saekja_vedur_is.py` í GitHub Actions á klukkutíma fresti og vistaðar í `vidvaranir.json`. Þær virka því aðeins þegar síðan er á GitHub Pages með sjálfvirknina í gangi; annars birtist tengill á vedur.is. Ef sóknin mistekst skrifar forritið villuskrá, svo síðan sýni aldrei gamlar viðvaranir sem gildar.

Forritið sækir viðvaranirnar úr straumi MeteoAlarm fyrir Ísland (`VIDVARANA_STRAUMUR` efst í skránni), þar sem Veðurstofan birtir viðvaranir sínar á alþjóðlega CAP-sniðinu. Ég gat ekki prófað strauminn sjálfan, aðeins lesturinn á tilbúnum CAP-gögnum. Eftir fyrstu keyrslu í GitHub Actions sérðu í keyrsluskránni línuna „Viðvaranir í gildi: N“ eða villuboð. Ef straumurinn virkar ekki má setja slóð á beinan CAP-straum Veðurstofunnar í staðinn, því forritið les bæði sniðin.

Ef viðvörun fylgja ekki nákvæm svæðismörk er hún teiknuð sem 60 km hringur um miðju spásvæðisins.

## Tungumál

Síðan er á íslensku en hægt er að velja ensku, dönsku, sænsku, pólsku, frönsku, kínversku og spænsku efst til hægri. Valið er munað í vafranum. Allar þýðingar eru í `I18N` ofarlega í `index.html`. Til að bæta við tungumáli afritarðu `en`-hlutann, gefur honum nýjan kóða (t.d. `de`) og þýðir textana.

Þýðingarnar voru gerðar af gervigreind. Láttu móðurmálsfólk lesa þær yfir, sérstaklega fyrirvarann.

## Síðurnar „Um síðuna“ og „Hvernig virkar þetta“

Þær eru í valmyndinni efst og á slóðunum `#um` og `#hvernig`. Textinn er í `sidur` í hverju tungumáli í `I18N`.

Fyrirvarinn um ábyrgð er almennur texti, ekki lögfræðiráðgjöf. Ef síðan verður mikið notuð eða tengd rekstri er skynsamlegt að láta lögfræðing fara yfir hann. Samkvæmt íslenskum lögum er til dæmis ekki hægt að undanskilja ábyrgð á stórfelldu gáleysi eða ásetningi; þess vegna stendur „að því marki sem lög leyfa“.

## Gestateljari

Teljarinn efst sýnir hve margir eru á síðunni samtímis. Venjulegt vefsvæði veit það ekki sjálft, svo teljarinn þarf þjónustu sem fylgist með opnum tengingum. Hann notar ókeypis Firebase Realtime Database frá Google:

1. Farðu á console.firebase.google.com og stofnaðu verkefni (ókeypis „Spark“-áskrift dugar).
2. Veldu „Build → Realtime Database → Create database“, veldu staðsetningu í Evrópu og „Start in locked mode“.
3. Undir „Rules“ seturðu þessar reglur og smellir á „Publish“:
   ```json
   {
     "rules": {
       "gestir": {
         ".read": true,
         "$id": { ".write": true, ".validate": "newData.isNumber() || !newData.exists()" }
       }
     }
   }
   ```
4. Farðu í „Project settings → General → Your apps“, veldu vefapp (`</>`), og afritaðu `firebaseConfig`.
5. Í `index.html` finnurðu línuna `const TELJARI={firebase:null ...` og setur stillingarnar í stað `null`, t.d.:
   ```js
   const TELJARI={firebase:{apiKey:"AIza…",authDomain:"verkefni.firebaseapp.com",databaseURL:"https://verkefni-default-rtdb.europe-west1.firebasedatabase.app",projectId:"verkefni"}};
   ```

Ef ekkert er stillt birtist teljarinn einfaldlega ekki. Hann geymir aðeins tímastimpil fyrir hverja opna tengingu, engar persónuupplýsingar.

## Veðurbreytingar og snjókorn

- **⚠️ Veðurbreytingar** (efst til hægri á kortinu) sýnir aðeins veður sem getur skipt máli fyrir öryggi á völdum degi. Talan á hnappnum er fjöldi tegunda.

  Kassinn er hafður lítill: hver tegund er ein lína með tákni, heiti og tíma, til dæmis „🧊 Hálka líkleg á vegum, 🕒 kl. 06–14 ▾“. Smellur á línu opnar nánari upplýsingar:
  - lýsingu og versta gildið,
  - **📍 svæði:** landshlutarnir þar sem þetta á við,
  - **📌 staðir á svæðinu:** allt að fjórir bæir eða kennileiti.

  Á meðan kassinn er opinn **litast reitirnir á kortinu** þar sem hver tegund á við, í sama lit og rammi línunnar. Þegar lína er opnuð er svæði hennar dregið fram og hin dofna. Kortið þysjar ekki, svo yfirsýn yfir landið helst. Aðeins ein lína er opin í einu, og smellur aftur lokar henni. Ef músin er yfir lituðum reit sést hvað á við þar og hvenær. Litirnir hverfa þegar kassanum er lokað.

  Efst í kassanum eru tveir rofar: **„Lita svæði á korti“** og **„⚠️ Viðvaranir Veðurstofunnar“**, svo hægt sé að slökkva á litunum þar sem þeir eru. Inni í hverju opnu atriði er **„🗺️ Sýna á korti“**, sem lætur svæðið blikka og færir kortið aðeins ef svæðið sést ekki. Kortið þysjar aldrei inn, svo yfirsýn yfir landið helst.

  Skilyrðin eru þröng, svo aðeins óvenjulegt eða skyndilegt veður komi fram: aðeins byggð og vegir (undir 400 m), næturfrost aðeins ef síðustu nætur voru frostlausar, og snjókoma í byggð ef hún er 3 cm eða meira, eða 1 cm þar sem ekki snjóaði daginn áður (á hálendi 10 cm). Á venjulegum degi getur því verið ekkert á listanum.

  Neðst stendur stutt að þetta séu ekki opinberar viðvaranir, með tengli á nánari fyrirvara á „Um síðuna“.

  Aðeins **óvenjulegt eða skyndilegt** veður birtist, og hvert atriði þarf að ná yfir að minnsta kosti tvo reiti. Venjulegt haustveður, eins og hvassviðri á hálendi eða næturfrost sem hefur staðið dögum saman, birtist ekki. Tegundirnar eru:
  - ⚠️ **Viðvaranir Veðurstofunnar**
  - 🧊 **Hálka líkleg á vegum** (rauður): í byggð, þegar rigning eða slydda fellur við frostmark (−1 til 1,5 °C), eða þegar frystir á blauta vegi eftir úrkomu.
  - ❄️ **Snjókoma** (blár): 5 cm eða meira í byggð, eða 2 cm þar sem ekki snjóaði daginn áður; á hálendi aðeins 15 cm eða meira.
  - 💨 **Hvassviðri** (grár): hviður 22 m/s í byggð, 30 m/s á hálendi.
  - 🌧️ **Mikil úrkoma** (dökkblár): 30 mm eða meira á sólarhring.
  - 🌙 **Næturfrost** (fjólublár): frost (−1 °C eða kaldara) að nóttu í byggð eftir dag sem náði 3 °C, aðeins þar sem næturnar á undan voru frostlausar.
  - 📉 **Snögg kólnun** (blágrænn): hámarkshiti í byggð fellur um 8 °C eða meira frá deginum áður.
  - 🥶 **Mikið frost** (ljósblár): −12 °C eða kaldara í byggð.

  Kassinn helst opinn og uppfærist þegar skipt er um dag.

  Þetta er reiknað úr spám líkananna og er ekki opinber viðvörun. Á „Um síðuna“ er kaflinn **„Veðurbreytingar og öryggi“**, sem útskýrir þetta, tekur fram að hvorki Vedra né Fjallverk beri ábyrgð á upplýsingunum, og bendir á vedur.is, umferdin.is, safetravel.is og 112.
- **🌦️ Lifandi veður** sýnir hreyfimerki á kortinu fyrir valinn dag. Rofinn „🌦️ Lifandi veður“ er sýnilegur á kortinu, undir Kortalögum, svo kveikja megi og slökkva með einum smelli:
  - ❄️ **Snjókoma:** snjókorn svífa niður þar sem spáð er að minnsta kosti 0,5 cm (mest 18 svæði).
  - 🌧️ **Rigning:** regndropar falla þar sem spáð er að minnsta kosti 3 mm af rigningu, ekki snjó (mest 14 svæði).
  - ☀️ **Sól:** sólir með geislum sem snúast hægt, þar sem sól er meira en rúman helming dagsins (kl. 9–18) og nánast þurrt (mest 12 svæði).
  - 💨 **Vindur:** hvítar vindlínur þar sem meðalvindur nær 13 m/s (mest 10 svæði).
  - 🌫️ **Þoka:** hægfara þokuslæður þar sem skyggni er undir 1 km í að minnsta kosti 3 klukkustundir (mest 10 svæði).
  - ☁️ **Skýjað:** ský sem líður hægt fram og aftur, þar sem alskýjað er allan daginn en þurrt (mest 8 svæði).

  Merkin rekast ekki hvert á annað. Lifandi veður er hnappur í verkfærastikunni vinstra megin á kortinu, undir „Hreinsa leit“, með grænum punkti þegar kveikt er. Smellur opnar lítinn glugga við hliðina: rofinn kveikir og slekkur á öllum merkjum, og táknin sex velja hvaða merki birtast. Glugginn lokast þegar smellt er utan hans eða ýtt á Esc.

## Litir, líkur og sími

- **Litir á númerum** fara frá grænu (besta tillagan) yfir gulbrúnt og appelsínugult í rautt (sísta tillagan). Í flokkunum Snjóflóðahætta og Versta veðrið fara þeir frá rauðu í appelsínugult.
- **📊 Líkur** eru mat á því að spáin standist, byggt á því hversu sammála veðurlíkönin eru og hve langt fram í tímann er spáð. Mest 90–95% næsta sólarhring þegar líkönin eru sammála, minna þegar lengra er spáð eða líkönin eru ósammála.
- **Í síma** færa tveir fingur kortið og einn fingur skrunar síðuna. Ef reynt er að færa kortið með einum fingri birtist stutt ábending. Topp 5/10/20 og „Sjá lista ↓“ eru fyrir ofan kortið, og uppfærsluhnappurinn heitir „↻ Uppfæra“.
- **↺ Hreinsa leit** er við hliðina á afþreyingarhnappnum, með eigin lit, svo honum sé ekki ruglað saman við „Sækja nýjustu spá“.

## Takmarkanir Open-Meteo og 429-villur

Open-Meteo er ókeypis en leyfir um 600 staðsetningar á mínútu og 5000 á klukkustund frá hverri IP-tölu. Á vinnustað deila allir sömu IP-tölu. Fari síðan yfir mörkin svarar Open-Meteo með villunni **429 (Too Many Requests)**. Síðan ver sig gegn því svona:

- **Geymsla í vafranum:** Svör frá Open-Meteo eru geymd í 45 mínútur, svo endurhleðsla og flakk milli flokka sækja ekkert að óþörfu. „Sækja nýjustu spá“ sækir nýtt ef geymda svarið er eldra en 10 mínútna.
- **Hraðatakmörkun:** Síðan heldur sig undir 590 staðsetningum á mínútu og 3600 á klukkustund, og bíður frekar en að fara yfir.
- **Sparnaður:** Staðaflokkar, valin svæði og nákvæmari leit sækja aðeins nákvæmasta líkanið (HARMONIE, 2,5 km) fyrir hvern stað. Grófari líkön (ECMWF, ICON) eru tekin úr næsta reit, því upplausn þeirra er hvort sem er svipuð og reitanna.
- **Hæðarleiðrétting:** Hiti úr næsta reit er leiðréttur fyrir hæðarmun staðarins og reitsins (0,65 °C á hverja 100 m).
- **Hámark 100 sýnapunktar:** Ef staðirnir eru dreifðari, eins og fjallatindar um allt land, nota allir spá úr næstu reitum, með hæðarleiðréttingu, og engar nýjar beiðnir eru sendar.
- **Endurtekning:** Komi 429 bíður síðan og reynir aftur. Ef þjónustan er áfram upptekin birtist skýr tilkynning og síðan reynir sjálf aftur eftir tvær mínútur.
- **Aldrei gervigögn:** Á alvöru síðunni birtast aldrei tilbúin gögn. Gervigögn birtast aðeins þar sem ekkert netsamband er, eins og í sýnidæminu á claude.ai.

Ef síðan verður mikið notuð gæti þurft greiddan aðgang að Open-Meteo, sem fylgir aðgangslykill og hærri mörk.

## Uppfærslur og nákvæmni

Á síðunni „Hvernig virkar þetta“ er kaflinn **Uppfærslur og nákvæmni**. Þar kemur fram hve oft veðurlíkön, síðan sjálf, gögn Veðurstofunnar og staðsetningar uppfærast, og hversu nákvæm spáin er eftir tíma, hita, vindi, úrkomu, upplausn og snjódýpt. Í kassanum „Hvaðan koma gögnin?“ stendur hvenær spáin var sótt og hvenær næsta sjálfvirka uppfærsla verður, með tengli á kaflann.

Textinn er almennur og varfærinn. Ef þú vilt breyta honum er hann í `I18N_NAKV` í `index.html`.

## Tákn og merkingar

Á síðunni „Um síðuna“, fyrir ofan „Hafa samband“, eru öll tákn síðunnar útskýrð: flokkar, veðurtákn, gildi, önnur tákn og litir einkunna og viðvarana. Kaflinn er byggður úr sömu textum og síðan notar, svo hann fylgir tungumálavalinu og uppfærist sjálfkrafa ef texta er breytt. Fallið heitir `taknskyring` í `index.html`.

## Hafa samband

Undir netfanginu á „Um síðuna“ er texti um Fjallverk, gönguhópinn sem stendur á bak við síðuna.

Neðst á síðunni „Um síðuna“ er kaflinn **Hafa samband** með netfanginu hello@vedra.is, á öllum tungumálum. Til að breyta netfanginu finnurðu `const NETFANG=` í `index.html`.

## Athugið

Þetta er hjálpartæki, ekki öryggisspá. Fyrir fjallaferðir og veiði skaltu líka skoða vedur.is, snjóflóðaspá og safetravel.is.


## ⚠️ Veðurbreytingar á kortinu

⚠️-hnappurinn efst til hægri á kortinu hefur lítinn rofa sem er **grænn á meðan svæðin sjást á kortinu**.

- **Fyrsti smellur** litar svæðin þar sem veðurbreytingar eiga við og opnar lítinn kassa, „Á kortinu“, með einni línu á hverja tegund (litur, tákn, heiti og tími).
- **▾ í kassanum felur kassann**, en svæðin haldast á kortinu svo hægt sé að skoða það óhindrað. Smellur á ⚠️ opnar kassann aftur.
- **Smellur á línu** dregur það svæði fram og lætur það blikka; smellur aftur sýnir öll svæðin jafnt.
- **Rofinn „⚠️ Viðvaranir Veðurstofunnar“** efst í kassanum kveikir og slekkur á opinberu viðvörununum á kortinu.
- **„ℹ️ Nánar“** opnar stóra kassann með öllum upplýsingum. ✕ á honum lokar aðeins honum; svæðin haldast.
- **„⏻ Slökkva á svæðum“** neðst í kassanum slekkur á svæðunum. Rofinn á ⚠️ verður þá grár.

Síðan man hvort svæðin voru sýnd.

## Nýjungar: einfaldara kort, stórt kort og útihlaup

- **Besta veðrið** er alltaf valið þegar síðan opnast. Aðrar stillingar (Topp 5/10/20, líkön, hamir eins og Tindar/Svæði) eru áfram munaðar.
- **Kortalög-mappan er farin.** Neðst til hægri (efst til hægri í tölvu) er aðeins **Landslag | Loftmynd** og rofinn **Litareitir** með litaskalanum „Síðra–Betra“. Viðvaranir Veðurstofunnar eru í ⚠️-kassanum, og Lifandi veður í verkfærastikunni.
- **⛶ Stækka kortið:** hnappur beint undir − í þysjunarstikunni. Kortið fyllir þá skjáinn, og skýr hnappur, **„✕ Minnka kortið“**, birtist efst. Esc virkar líka. Í síma má færa stóra kortið með einum fingri.
- **Verkfærastikan** sýnir aðeins tákn (⬚ 📍 ↺ 🌦️), bæði í tölvu og síma, svo hún taki lítið pláss. Í tölvu birtist heitið strax við hliðina þegar músin fer yfir tákn. Heitin eru líka til staðar fyrir skjálesara.
- **Uppfæra-hnappurinn í síma** er í línunni með „② Hvenær?“, hægra megin.
- **🏃 Útihlaup** (í Íþróttum): hlaupaleiðir, gönguleiðir, skógarstígar og hlaupabrautir úr OpenStreetMap, með vali **🏃 Hlaupaleiðir | 🗺️ Svæði**. Einkunnin metur lítinn vind, svalt veður (best 5–14 °C) og þurrt milli kl. 7 og 21. Sami stígur í mörgum bútum birtist aðeins einu sinni.


## Bæir á kortinu og viðvaranir

- **🏘️ Bæir:** litlir hvítir punktar með daufum rauðum hring fyrir **77 helstu bæi og kaupstaði** landsins, skipt eftir landshlutum (listinn `KAUPSTADIR` í `index.html`). Síðan sækir borgir, bæi og þorp úr OpenStreetMap, en sýnir aðeins þorp sem eru á listanum, því margir íslenskir bæir (til dæmis Hvammstangi, Hella og Vík) eru skráðir sem þorp þar. Bæir af listanum sem finnast ekki í OpenStreetMap birtast með hnitum listans. Smáþorp og sveitabæir birtast ekki. Nafnið birtist þegar músin fer yfir punkt. Rofinn „🏘️ Bæir“ er við hliðina á Litareitum. Til að bæta bæ við listann skaltu bæta línu við `KAUPSTADIR`.
- **Viðvaranir Veðurstofunnar** eru alltaf á þegar síðan opnast. Rofinn í ⚠️-kassanum virkar áfram, en sú stilling gildir aðeins þar til síðan er opnuð næst.


## 🔎 Leit að stað

Í kassanum með lýsingu flokksins, fyrir ofan kortið, er leitarreiturinn **„Hvar ertu? Bær eða gata“**.

- **Bæir:** tillögur birtast strax úr bæjalistanum á meðan skrifað er. Leitin þolir að séríslenskir stafir vanti, svo „isafjordur“ finnur Ísafjörð og „thorlakshofn“ Þorlákshöfn.
- **Götur og heimilisföng:** neðst í tillögunum er „🔍 Leita að „…“ (götur og heimilisföng)“. Hann leitar í **Nominatim**, opinni heimilisfangaleit OpenStreetMap, þegar hann er valinn eða ýtt er á Enter. Nominatim leyfir ekki leit við hvern staf, svo síðan leitar aðeins þá.
- **Þegar staður er valinn** þysjar kortið að honum (nær fyrir götur en bæi), og blár hringur blikkar á staðnum í nokkrar sekúndur.
- Örvatakkar og Enter virka í tillögunum, og Esc tæmir reitinn.


## Nýjast: spjald, rofi og næmari veðurbreytingar

- **Upplýsingaspjaldið** í tölvu er nú hægra megin við verkfærastikuna og nær frá toppi kortsins og nánast alla leið niður. Það fær því góða hæð líka í lágum vafraglugga. Í síma er það neðst eins og áður.
- **⚠️ Veðurbreytingar:** rofinn á pillunni er sjálfstæður hnappur og kveikir eða slekkur *aðeins* á veðurbreytingasvæðunum. Smellur á textann opnar eða felur kassann. Í kassanum eru **opinberar viðvaranir Veðurstofunnar í eigin hluta** neðst, með eigin rofa, svo ekki sé ruglað saman spá síðunnar og opinberum viðvörunum.
- **Næmari skilyrði:**
  - 💨 **Hvassviðri** í byggð frá hviðum 18 m/s eða meðalvindi 13 m/s; á hálendi frá hviðum 25 m/s eða meðalvindi 18 m/s.
  - 🌬️ **Skafrenningur (nýtt)** í byggð: vindur 10 m/s í frosti og snjór á jörðu eða snjókoma, í að minnsta kosti tvær klukkustundir. Hættulegur á vegum vegna skyggnis.
  - 🌧️ **Mikil úrkoma** frá 20 mm á sólarhring.


## Sundlaugar: fleiri laugar

- Laugar sem skráðar eru í OpenStreetMap með aðgangseyri (`access=customers`) eru nú teknar með; aðeins einkalaugar eru útilokaðar. Áður duttu margar almenningslaugar út af þessum sökum.
- Síðan leitar líka að stöðum sem heita „Sundlaug …“, „Sundhöll …“ eða enda á „-laug“, ef þeir eru skráðir sem íþróttamannvirki eða bygging.
- Í Sundi er bilið milli staða á Topp-listanum 0,8 km (2 km í öðrum staðaflokkum), svo nálægar laugar eins og Seltjarnarneslaug og Vesturbæjarlaug geti birst hlið við hlið.
- Varalistinn (ef OpenStreetMap svarar ekki) hefur 29 laugar, meðal annars allar helstu laugar höfuðborgarsvæðisins.
- Ef laug vantar enn er hægt að skrá hana á openstreetmap.org sem `leisure=swimming_pool` með nafni. Hún birtist þá á síðunni innan viku.

- Ef OpenStreetMap svarar ekki og varalistinn er notaður, reynir síðan aftur í bakgrunni eftir 45 sekúndur (mest þrisvar) og skiptir yfir í heildarlistann þegar hann kemur. Síðan bíður nú allt að 45 sekúndur eftir svari áður en varaþjónn er reyndur.

- **Innbyggður sundlaugalisti:** `SUNDLAUGAR` í `index.html` hefur 106 laugar, skipt eftir landshlutum. Hann er sameinaður við OpenStreetMap: þar sem OpenStreetMap hefur laugina (innan 1,2 km) eru nákvæm hnit þaðan notuð, en annars hnit úr listanum. Ef OpenStreetMap svarar ekki er listinn notaður einn og sér, svo Sund virkar alltaf vel. Hnit í listanum eru áætluð (oft miðja bæjarins), sem dugar fyrir veðurspána. Til að bæta laug við skaltu bæta línu við `SUNDLAUGAR`.


## Fjöll: fleiri tillögur

- Fjallalistinn er sóttur úr sömu gögnum og Landslagskortið (OpenStreetMap): allir nafngreindir **tindar og eldfjöll yfir 200 m**, auk fjallgarða og hryggja. (Hæðir voru prófaðar en teknar út aftur, því fyrirspurnin varð of þung fyrir OpenStreetMap-þjóninn.)
- Fjöll með sama nafni eru aðeins sameinuð ef þau eru innan 1,5 km hvort frá öðru (til dæmis tindur og eldfjall skráð á sama fjallið). Öll fjöll sem bera sama nafn víða um land, eins og Búrfell, birtast því hvert fyrir sig.
- Á Topp-listanum þurfa að vera 3 km milli fjalla (áður 6), svo fleiri fjöll komist að. Með **⬚ Velja svæði** sýnir listinn bestu fjöllin innan valins svæðis.


## ⛑️ Á eigin ábyrgð (Fjallganga)

Í Fjallgöngu birtist viðvörun á tveimur stöðum:
- **Efst í listanum:** „⛑️ Fjallganga er alltaf á eigin ábyrgð, og listinn er ekki tæmandi.“
- **Í spjaldi hvers fjalls** (bæði í Tindum og Svæðum): appelsínugulur kassi, „⛑️ Á eigin ábyrgð“, með sömu setningu og hnappnum „Lesa meira“. Hann opnar nánari texta um að listinn segi ekkert um gönguleiðir, færð eða hættur (snjóflóð, grjóthrun, jökulsprungur), að taka þurfi réttan búnað, og að skilja eftir ferðaáætlun á safetravel.is.

Textinn er þýddur á öll tungumálin og er í `ABYRGD` í `index.html`.


## 🥾 Gönguleiðir (nýr flokkur í Útivist)

31 gönguleið (listinn `GONGULEIDIR` í `index.html`):
- **Fjöldaga leiðir:** Laugavegurinn, Fimmvörðuháls, Hellismannaleið, Sveinstindur – Skælingar, Strútsstígur, Lónsöræfi, Víknaslóðir, Kjalvegur hinn forni, Öskjuvegurinn, Jökulsárgljúfur.
- **Hornstrandir (6):** Hesteyri – Hornvík, Veiðileysufjörður – Hornvík, Hornvík – Hlöðuvík, Aðalvík – Hesteyri, Hornvík – Reykjarfjörður og Hornbjarg.
- **Dagsferðir:** Leggjabrjótur, Glymur, Síldarmannagötur, Esja (Þverfellshorn), Reykjadalur, Hengill (Vörðuskeggi), Askja og Víti, Kerlingarfjöll (Hveradalir), Landmannalaugar (Bláhnúkur), Kristínartindar, Stórurð.
- **Jöklar og háir tindar:** Hvannadalshnúkur, Snæfellsjökull, Snæfell, Hekla.

Til að bæta leið við skaltu bæta færslu við `GONGULEIDIR` með nafni, lengd (km), erfiðleika (1–3), mánuðum þegar leiðin er fær, og dagleiðum (nafn, breidd, lengd, hæð fyrir hvern áningarstað).

- Hver leið skiptist í **dagleiðir**, og hver áfangi er metinn **á réttum degi** (dagur 1 á valinn dag, dagur 2 á þann næsta, og svo framvegis). **Versti áfanginn vegur þyngst.**
- Leiðirnar eru teiknaðar sem **línur á kortinu**, litaðar eftir einkunn áfanga (grænt, gult, rautt).
- Spjald leiðar sýnir lengd, áfanga dag fyrir dag, **besta upphafsdaginn** í spánni og ⛑️ viðvörunina.
- Utan opnunartíma (flestar hálendisleiðir júlí–september) lækkar einkunnin og spjaldið segir hvenær leiðin er yfirleitt fær.
- Línurnar eru einfaldaðar (milli áningarstaða) og henta ekki til rötunar. Spáin nær 5 daga fram, svo lengri leiðir eru aðeins metnar að hluta.

## Annað

- **Merkið „Vedra“** efst til vinstri endurhleður síðuna.
- **💨 Hvassviðri** í veðurbreytingum er nú appelsínugult í stað daufgrás, svo það sjáist betur.


## Fjallalisti í eigin gagnasafni (`fjoll.json`)

OpenStreetMap-þjónninn takmarkar fjölda fyrirspurna frá hverjum notanda. Þegar margir staðalistar voru sóttir við opnun gat fjallafyrirspurnin fengið synjun, og síðan féll þá á lítinn varalista, svo ekkert kom á afmörkuðum svæðum.

- **Sjálfvirknin á GitHub** (`saekja_vedur_is.py`) sækir nú alla nafngreinda tinda, eldfjöll og fjallgarða úr OpenStreetMap **einu sinni í viku** og vistar í **`fjoll.json`** í safninu (um 3000 færslur).
- **Síðan les `fjoll.json` fyrst** af vedra.is. Það er hratt og óháð kvóta OpenStreetMap. Aðeins ef skráin finnst ekki spyr síðan OpenStreetMap beint, eins og áður.
- **Hlaupaleiðir** eru ekki lengur sóttar í bakgrunni við opnun, heldur aðeins þegar Útihlaup er valið.

**Til að búa skrána til strax:** Actions → „Sækja spá og viðvaranir Veðurstofunnar“ → Run workflow. Í útkomunni á að standa „Fjallalisti uppfærður: … tindar og fjallgarðar“, og `fjoll.json` birtist í safninu.

- **Hæðarmörk fjalla:** á landslistanum birtast aðeins fjöll 200 m og hærri, svo hann fyllist ekki af hólum. Á afmörkuðu svæði (⬚ Velja svæði) birtast líka minni fjöll, frá 80 m, til dæmis Búrfell í Ölfusi (177 m).


## Fjallganga: hæðarval og eyjar

- **Hæðarval:** í Fjallgöngu (Tindar) er hnapparöð undir Topp 5/10/20: **„Hæð: Öll | Undir 300 m | 300–700 m | Yfir 700 m“**, lituð daufgræn, daufgul og daufrauð. „Öll“ (sjálfgefið) sýnir fjöll frá **200 m á landinu** og frá **80 m á afmörkuðu svæði**; „Undir 300 m“ sýnir fell frá 80 m. Valið er munað.
- **Hæðir í þéttbýli:** nafngreindar hæðir undir 250 m innan 10 km frá miðbæ Reykjavíkur og 2,5 km frá öðrum bæjum eru ekki tillögur, því þær eru oft skráðar sem tindar í OpenStreetMap þó þær séu hverfi eða ásar í byggð. Hærri fjöll nálægt bæjum (Esja, Úlfarsfell, Helgafell) haldast inni.
- **Óaðgengilegar eyjar:** fjöll á Surtsey, úteyjum Vestmannaeyja (allt nema Heimaey), Eldey og nærliggjandi skerjum, Málmey og Hvalbak eru ekki tekin með. Byggðar eyjar eins og Heimaey, Grímsey, Hrísey og Flatey haldast inni (kassarnir eru í `OADGENGILEGT` í `index.html`).
- **⛑️ Gönguleiðir:** viðvörunin „Gönguferðir eru alltaf á eigin ábyrgð, og listinn er ekki tæmandi“ birtist nú líka efst í gönguleiðalistanum. Í spjaldi hverrar leiðar segir „Lesa meira“ að línurnar henti ekki til rötunar, og minnir á vöð, færð, kort og áttavita eða GPS.


## Fjallganga: þekkt fjöll og röðun

- **Þekkt göngufjöll** (um 45, listinn `THEKKT_FJOLL` í `index.html`, til dæmis Esja, Vífilsfell, Hengill, Keilir, Helgafell, Úlfarsfell, Akrafjall, Kirkjufell, Súlur og Herðubreið) fá **6 stiga forgang í röðun**. Forgangurinn er ekki birtur í einkunninni; hann tryggir að þekkt fjöll komist á listann þegar veðrið er gott á þeirra svæði.
- **Bil á landslistanum** er 6 km milli fjalla (1,5 km á afmörkuðu svæði), svo listinn dreifist um landið og fyllist ekki af lágum fellum af sama blettinum.
- **Á landslistanum** eru aðeins fjöll með skráða hæð (200 m og hærri). Staðir án skráðrar hæðar, sem eru yfirleitt litlir hólar, birtast aðeins á afmörkuðum svæðum.
- **Eldstöðvakerfi** (til dæmis „Reykjanes/Svartsengi volcanic system“) eru skráð sem eldfjöll í OpenStreetMap en eru ekki tillögur.
- Af hverju lág fell unnu áður: hiti er reiknaður fyrir hæð hvers fjalls (0,65 °C á 100 m), svo innan sama veðurreits fær lægra fjall alltaf aðeins hlýrri spá og hærri einkunn.


## Merkið: stofnár

Stofnárið **2026** stendur í litlum, gisnum stöfum undir merkinu, bæði í haus síðunnar og í `vedra_merki_texti.svg`. Merkið eitt sér (`vedra_merki.svg`, til dæmis fyrir tákn í vafraflipa) er óbreytt.


## Tungumálaval

Efst í hægra horni er lítil pilla: **IS | EN | 🌐 ▾**. Íslenska og enska skipta með einum smelli; 🌐 opnar öll átta tungumálin. Ef annað tungumál en íslenska eða enska er valið sýnir hnötturinn kóða þess, til dæmis „DA“ eða „中文“. Valið er munað.


## 🛖 Skálar og skýli

- Í **Gönguleiðum, Fjallgöngu og Rjúpnaveiði** birtist lína með tveimur rofum í kortastýringunni efst til hægri, fyrir neðan Litareiti og Bæi:
  - **Skálar** (rauð hús): fjallaskálar og gönguskálar, til dæmis skálar Ferðafélagsins.
  - **Skýli** (gulir hringir með litlu dökku húsi): smáskýli, veðurskýli og neyðarskýli. Þau sem eru greinilega merkt sem neyðarskýli í OpenStreetMap fá dökkan kross í gula hringnum.
- Báðir rofar eru á sjálfgefið og valið er munað. Nafn, tegund, hæð og rekstraraðili birtast við músarbendingu; smellur opnar lítinn glugga.
- Gögnin koma úr `skalar.json`, sem sjálfvirknin uppfærir vikulega úr OpenStreetMap (síðan spyr OpenStreetMap beint ef skráin finnst ekki).
- **ⓘ Hnit:** í glugganum sem opnast við smell á skála eða skýli er hnappurinn „ⓘ Hnit“. Hann sýnir hnitin sem tugabrot (fyrir GPS og síma) og í gráðum, mínútum og sekúndum, með hnappnum „📋 Afrita“ (afritar t.d. „63.99057, -19.06134“). Smellur utan gluggans lokar honum.
- Fá neyðarskýli Landsbjargar eru merkt sem slík í OpenStreetMap; flest eru aðeins skráð sem „skýli“. Með opinberum lista frá Landsbjörg mætti merkja þau öll.


## Sundlaugar: sameining og bil

- Sundlaugalistinn (`SUNDLAUGAR`) hefur nú 109 laugar, meðal annars Bjarnalaug á Akranesi, Sundlaugina á Hólum í Hjaltadal og Sundlaugina á Árskógi.
- Laug af listanum er talin sú sama og laug úr OpenStreetMap ef þær eru innan 300 m, eða innan 1,2 km **og með líkt nafn**. Þannig haldast tvær laugar í sama bæ aðskildar (til dæmis Bjarnalaug og Jaðarsbakkalaug).
- Bil milli lauga á Topp-listanum er 300 m.


## Smáatriði

- **⚠️ Veðurbreytingakassinn** lokast nú við smell hvar sem er utan hans (á kortinu, í hliðarstikunni o.s.frv.) og með Esc. Svæðin haldast á kortinu; ⚠️ opnar kassann aftur og rofinn slekkur á svæðunum.
- **Sundlaugar:** laug af innbyggða listanum telst sú sama og laug í OpenStreetMap aðeins ef þær eru innan 80 m (sama bygging), eða innan 1,2 km og með líkt nafn. Bil milli lauga á listanum er 0,1 km. Þannig haldast tvær laugar í sama bæ aðskildar, til dæmis Jaðarsbakkalaug og Bjarnalaug á Akranesi.

- **Útgáfunúmer** stendur neðst á „Um síðuna“ (til dæmis „v. 2026-10-30c“) og í `VEDRA_UTGAFA` í `index.html`. Ef breyting virðist ekki hafa skilað sér er auðvelt að sjá hvort vafrinn sýni nýjustu útgáfuna.
- **Geymdir staðalistar:** þegar úrvinnslu staðalista er breytt þarf að hækka geymslulykilinn (`bs:listi14:`), annars notar vafrinn gamla listann í allt að viku.

- **Útgáfunúmer** stendur neðst á „Um síðuna“ (til dæmis „v. 2026-10-30c“). Ef breyting virðist ekki hafa skilað sér má bera það saman við útgáfuna í `index.html` (`VEDRA_UTGAFA`). Hækka skal númerið við hverja afhendingu.
- **Geymdir staðalistar:** þegar breytt er hvernig staðalisti er byggður þarf að hækka geymslulykilinn `bs:listiNN:` (nú 14), annars notar vafri notandans gamla listann í allt að viku.


## 🎬 Kynningarmyndbönd á „Hvernig virkar þetta“

Neðst á „Hvernig virkar þetta“, undir fyrirsögninni „🎬 Myndbönd“, eru tvö myndbönd (hvort birtist aðeins ef skráin er í safninu; síðan finnur þau líka undir nöfnum sem enda á `.mp4.mp4`, sem Windows býr stundum til):

- **`kynning.mp4`**: „Svona virkar Vedra“ (um 1½ mín.): afþreying og dagur, kortið og spjald staðar, tindar á svæði og hæðarbil, tindur með viðvörun, veðurbreytingar, skálar og hnit, útilega og leit.
- **`kynning_svaedi.mp4`**: „Besta veðrið á þínu svæði“ (um 40 sek.): hvernig ⬚ Velja svæði finnur bestu blettina innan ramma, og „Allt landið“ fer til baka.

Hvort myndband fær forsíðu í litum Vedra; stýringar vafrans birtast þegar ýtt er á það. Í tölvu standa myndböndin hlið við hlið, í síma hvort undir öðru. Myndirnar voru gerðar í Motion á claude.ai; til að uppfæra: opna myndina → Export (MP4) → hlaða upp undir réttu nafni.


## Leitarvélar og deiling (útgáfa 2026-12-06a)

- `<head>` inniheldur nú titil, lýsingu, canonical-slóð, Open Graph-merki og JSON-LD. Titill flipans er „Vedra – …“ í stað gamla nafnsins.
- `robots.txt` og `sitemap.xml` í rót safnsins segja leitarvélum að skrá síðuna.
- `vedra_deilimynd.png` (1200×630) birtist þegar hlekk á vedra.is er deilt á Facebook, Messenger, Slack o.fl.
- Google Search Console: Domain-eign `vedra.is`, staðfest með TXT-færslu á Cloudflare; sitemap: `sitemap.xml`.


## Skýrari texti um einkunnina (útgáfa 2026-12-20a)

- Á „Hvernig virkar þetta“, í kaflanum „Einkunnin 0–100“, var ekki sagt hvernig þættir á bilinu 0–1 verða að einkunn á bilinu 0–100. Setningin segir nú: „… og vegið meðaltal þáttanna gefur einkunn frá 0 til 100.“
- Breytt á öllum 8 tungumálunum (`sidur.hvernig` í hverju tungumáli í `I18N`). Útreikningurinn sjálfur er óbreyttur.
