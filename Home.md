Liikennetilanne REST rajapinnan sisällön dokumentaatio

https://services1.arcgis.com/rhs5fjYxdOG1Et61/ArcGIS/rest/services 

Kuvaus
Liikennetilanne-palvelun julkinen Rest-rajapinta. Rajapinnasta saa haettua Liikenneviraston tuottamaa liikenteeseen liittyvää dataa. 

Tekninen kuvaus
Rajapinta on toteutettu ArcGis Online rajapintapalveluna. Tarkempaa kuvausta rajapinnan toiminnallisuuksista löytyy osoitteesta: http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/ Tähän rajapintaan liittyvät dokumentaatiot löytyvät kohdasta Your own services -> Feature Service.
Rajapinnan kaikki tiedot ovat muodoltaan Feature Service. Rajapinnan kautta käyttäjä pystyy ainoastaan hakemaan tietoa, kirjoitusoikeuksia on ainoataan rajapinnan ylläpitäjällä. 
Rajapinta toimii ainoastaan https-protokollalla.

Sijaintitiedot 
Kaikki koordinaattisijainnit ovat EUREF-FIN koordinaatistossa.

Rajapinnat

/Aikataulurivit/FeatureServer/0
Junien aikataulut, yksi rivi vastaa yhden junatapahtuman asemalla (Lähtö/saapuminen). 
Kenttien tiedot:
•	OBJECTID (type: esriFieldTypeOID, nullable: false) ArcGis Onlinen antama ID
•	RIVI_ID (type: esriFieldTypeString, nullable: false) Tapahtuman ID Liikennetilanne palvelussa
•	LIIKENPAIK (type: esriFieldTypeString, nullable: false) Juna-aseman tunnus
•	TAPAHTUMA (type: esriFieldTypeString, nullable: false) Tapahtuman tyyppi (LAHTO/SAAPUMINEN)
•	RAIDE (type: esriFieldTypeString, nullable: false) Juna-aseman raide.
•	AIKA_SUUNN (type: esriFieldTypeDate, nullable: true) Tapatuman aikataulun mukainen suunniteltu aika. 
•	AIKA_ENNUS (type: esriFieldTypeDate, nullable: true) Tapahtuman ennustettu aika. 
•	AIKA_TOTEU (type: esriFieldTypeDate, nullable: true) Tapahtuman toteutettu aika.
•	POIKKEAMA (type: esriFieldTypeSmallInteger, nullable: false) suunniteltun tai ennustetun ja toteutetun ajan poikkeama. 
•	PERUTTU (type: esriFieldTypeSmallInteger, nullable: false) Tieto onko kyseinen tapahtuma peruttu vai ei (0 = ei peruttu ja 1 = peruttu)
•	JUNANRO (type: esriFieldTypeSmallInteger, nullable: false) Junan virallinen numero
•	LAHIJUNA (type: esriFieldTypeInteger, nullable: true) Onko juna lähijuna vai kaukojuna (0 = kaukojuna ja 1 = lähijuna)
•	LAHTOASEMA_EXTRA (type: esriFieldTypeString, nullable: true) Junan toinen lähtöasema jos tämä muuttuu matkan aikana. (Esim. I ja P juna Helsinki – Lentoasema – Helsinki)
•	PAATEASEMA_EXTRA (type: esriFieldTypeString, nullable: true)  Junan toinen pääteasema jos tämä muuttuu matkan aikana. (Esim. I ja P juna Helsinki – Lentoasema – Helsinki)
•	VARI (type: esriFieldTypeSmallInteger, nullable: true) Tapahtuman väritys Liikennetilanne palvelussa. (0 = peruttu, 1 = normaali, 2 = keltainen, 3 = punainen)
•	geometry (type: Point) Tapahtumalla ei ole sijaintia. 

/Hairio/FeatureServer/0
Pistemmäiset tiehäiriöt tiedot ovat Häti –järjestelmän käyttämä InfoXML muodossa. Tietojen selitykset löytyvät mm. tästä: http://www.kalkati.net/content/ltk/data/TieliikenteenTiedot/LiikenneHairioInfo/LiikennehairioInfo_v5%200_fi_eng.doc
•	OBJECTID (type: esriFieldTypeOID, nullable: false) ArcGis Onlinen antama ID
•	SNMID (type: esriFieldTypeInteger, nullable: true) HÄTI:ssä SNM
•	ERFID (type: esriFieldTypeInteger, nullable: true) HÄTI:ssä ERF
•	TPI (type: esriFieldTypeString, nullable: true)
•	TRO1 (type: esriFieldTypeString, nullable: true)
•	TRO2 (type: esriFieldTypeString, nullable: true)
•	INP (type: esriFieldTypeString, nullable: true)
•	SOT (type: esriFieldTypeString, nullable: true)
•	CO1X (type: esriFieldTypeInteger, nullable: true)
•	CO1Y (type: esriFieldTypeInteger, nullable: true)
•	CO2X (type: esriFieldTypeInteger, nullable: true)
•	CO2Y (type: esriFieldTypeInteger, nullable: true)
•	ICOX (type: esriFieldTypeInteger, nullable: true)
•	ICOY (type: esriFieldTypeInteger, nullable: true)
•	ARE (type: esriFieldTypeString, nullable: true)
•	ARE2 (type: esriFieldTypeString, nullable: true)
•	RNO (type: esriFieldTypeSmallInteger, nullable: true)
•	RNA (type: esriFieldTypeString, nullable: true)
•	LCOfCode (type: esriFieldTypeInteger, nullable: true)
•	LCOsCode (type: esriFieldTypeInteger, nullable: true)
•	LFNs (type: esriFieldTypeString, nullable: true)
•	DSL (type: esriFieldTypeDouble, nullable: true)
•	DPL (type: esriFieldTypeDouble, nullable: true)
•	SUP (type: esriFieldTypeString, nullable: true)
•	RDI (type: esriFieldTypeString, nullable: true)
•	STA (type: esriFieldTypeString, nullable: true)
•	STO (type: esriFieldTypeString, nullable: true)
•	DOP (type: esriFieldTypeString, nullable: true)
•	PHRNumber (type: esriFieldTypeInteger, nullable: true)
•	PHRCode (type: esriFieldTypeString, nullable: true)
•	PRVCode (type: esriFieldTypeInteger, nullable: true)
•	SNA (type: esriFieldTypeString, nullable: true)
•	PRV2Code (type: esriFieldTypeInteger, nullable: true)
•	SYMBOLOGY (type: esriFieldTypeSmallInteger, nullable: true)
•	PHRNumber2 (type: esriFieldTypeInteger, nullable: true)
•	PHRNumber3 (type: esriFieldTypeInteger, nullable: true)
•	PHRNumber4 (type: esriFieldTypeInteger, nullable: true)
•	PHRCode2 (type: esriFieldTypeString, nullable: true)
•	PHRCode3 (type: esriFieldTypeString, nullable: true)
•	PHRCode4 (type: esriFieldTypeString, nullable: true)
•	AttUnits (type: esriFieldTypeString, nullable: true)
•	AttSev (type: esriFieldTypeSmallInteger, nullable: true)
•	TIT (type: esriFieldTypeString, nullable: true)
•	MES (type: esriFieldTypeString, nullable: true)
•	LFNf (type: esriFieldTypeString, nullable: true)
•	LDT (type: esriFieldTypeString, nullable: true)
•	TIM (type: esriFieldTypeString, nullable: true)
•	ATTCodes (type: esriFieldTypeString, nullable: true)
•	ATTValues (type: esriFieldTypeString, nullable: true)
•	DIV (type: esriFieldTypeString, nullable: true)
•	ROAD_NR (type: esriFieldTypeInteger, nullable: true) HÄTI:ssä RNO
/Hairio/FeatureServer/1
Viivamaiset tiehäiriöt tiedot ovat Häti –järjestelmän käyttämä InfoXML muodossa. Katso /Hairio/FeatureServer/0 –kohta.
/Juna_Syytietorivit/FeatureServer/0
Lisää tietoa perutetuista junista, junien myöhästymisistä jne.
•	OBJECTID (type: esriFieldTypeOID, nullable: false) ArcGis Onlinen antama ID
•	SYYRIVIID (type: esriFieldTypeString, nullable: true) Liikennetilannepalvelun antama ID
•	SELITE (type: esriFieldTypeString) Selite tekstikenttä.
•	SYYKOODI (type: esriFieldTypeString, nullable: true) Liikenneviraston käyttämä syykoodi
•	SYYLUOKKA (type: esriFieldTypeString, nullable: true) Liikenneviraston käyttämä syyluokka
•	LIIKENPAIK (type: esriFieldTypeString, nullable: true) Kyseisen aseman lyhenne. 
•	geometry (type: Point) Syytiedolla ei ole sijaintia. 
/Junat/FeatureServer/0
Junien tiedot
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	JUNANRO (type: esriFieldTypeSmallInteger, nullable: true) Junan numero
•	LAHTOPAIVA (type: esriFieldTypeDate, nullable: true) Lähtöpäivämäärä ja aika
•	JUNALAJI (type: esriFieldTypeString, nullable: true) Junan laji (Kaukoliikenne/Lähiliikenne)
•	JUNATYYPPI (type: esriFieldTypeString, nullable: true) Junan tyyppi, esim IC
•	LINJATUNNU (type: esriFieldTypeString, nullable: true) Lähiliikenteen linjatunnus
•	KULUSSA (type: esriFieldTypeSmallInteger, nullable: true) Tieto onko juna kulussa tällä hetkellä (0 = ei, 1= kyllä)
•	PERUTTU (type: esriFieldTypeSmallInteger, nullable: true) Tieto onko juna kokonaan peruttu (0 = ei, 1= kyllä)
•	PAATEASEMA (type: esriFieldTypeString, , nullable: true) Junan aikataulun mukainen pääteasema.
•	LAHTOASEMA (type: esriFieldTypeString, nullable: true) Junan aikataulun mukainen lähtöasema.
•	PAATEASEMA_TOD (type: esriFieldTypeString, nullable: true) Junan todellinen pääteasema (jos juna osittain peruttu).
•	LAHTOASEMA_TOD (type: esriFieldTypeString, nullable: true) Junan todellinen lähtöasema (jos juna osittain peruttu).
•	OSITTAIN_PERUTTU (type: esriFieldTypeSmallInteger, nullable: true) Onko juna osittain peruttu (0 = ei, 1= kyllä)
•	LAHTOASEMA_PER (type: esriFieldTypeString, nullable: true) Asema mistä lähtien juna on osittain peruutettu, jos on. 
•	PAATEASEMA_PER (type: esriFieldTypeString, nullable: true) Asema mihin asti juna on osittain peruutettu, jos on. 
•	geometry (type: Point) junalla ei ole tässä palvelussa sijaintia.

/Kelijakso_PK/FeatureServer/0
https://github.com/finnishtransportagency/digitraffic/wiki/Tiejaksojen%20keliennusteet 

/LAM/FeatureServer/0
Sisältää LAM (Liikenteen Automaattinen Mittaus)–asemien mittaustiedot. Viestissä on kullekin LAM-asemalle liikennemäärä molempiin suuntiin, ja mitattu keskinopeus molempiin suuntiin.
Viesti päivitetään, kun Liikenneviraston palvelimelta saadaan uudet LAM –asemien tiedot. Tyypillisesti siis kerran 5 minuutissa.
https://github.com/finnishtransportagency/digitraffic/wiki/Ajantasaiset%20LAM%20mittaustiedot 
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	lamid (type: esriFieldTypeInteger, nullable: true) aseman tunniste
•	tie (type: esriFieldTypeInteger, nullable: true) tien numero
•	osa (type: esriFieldTypeInteger, nullable: true) tien osa
•	etaisyys (type: esriFieldTypeInteger, nullable: true) etäisyys tieosan alusta
•	lam_x (type: esriFieldTypeInteger, nullable: true) lam-aseman x-koordinaatti
•	lam_y (type: esriFieldTypeInteger, nullable: true) lam-aseman y-koordinaatti
•	ed_x (type: esriFieldTypeInteger, nullable: true) edellisen lam-aseman x-koordinaatti
•	ed_y (type: esriFieldTypeInteger, nullable: true) edellisen lam-aseman y-koordinaatti
•	seur_x (type: esriFieldTypeInteger, nullable: true) seuraavan lam-aseman x-koordinaatti
•	seur_y (type: esriFieldTypeInteger, nullable: true) seuraavan lam-aseman x-koordinaatti
•	suunta (type: esriFieldTypeInteger, nullable: true) Suunta 1 asteina. 
•	Symbology (type: esriFieldTypeSmallInteger, nullable: true) Aseman symboli Liikennetilanne-palvelussa.
•	UTC (type: esriFieldTypeDate, nullable: true) yksittäisen aseman tietojen päivityshetki UTC ajassa
•	Localime (type: esriFieldTypeDate, nullable: true) yksittäisen aseman tietojen päivityshetki paikallista aikaa
•	Trafficvolume1 (type: esriFieldTypeInteger, nullable: true) 5 minuutin liikennemäärä suuntaan 1 (0 => 1-2 autoa/5 min, 5 => 5-6 autoa/5 min, jne.)
1 on tierekisteriosoitteen mukaan kasvavaan suuntaan
•	Trafficvolume2 (type: esriFieldTypeInteger, nullable: true) 5 minuutin liikennemäärä suuntaan 2, tierekisteriosoitteen mukaan laskevaan suuntaan
•	Averagespeed1 (type: esriFieldTypeSingle, nullable: true) keskinopeus suuntaan 1
•	Averagespeed2 (type: esriFieldTypeSingle, nullable: true) keskinopeus suuntaan 2
•	Laststaticdataupdate (type: esriFieldTypeDate, nullable: true)
•	Freeflowspeed1 (type: esriFieldTypeDouble, nullable: true) 
•	Freeflowspeed2 (type: esriFieldTypeDouble, nullable: true)
•	Suunta_1 (type: esriFieldTypeString, nullable: true) Suunta 1 selitys
•	Suunta_2 (type: esriFieldTypeString, nullable: true) Suunta 2 selitys
•	MeasurementTime (type: esriFieldTypeString, nullable: true) yksittäisen aseman tietojen päivityshetki stringinä

/Merivaroitukset/FeatureServer/0
Merialueen pistemäiset varoitukset. 
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	NUMERO (type: esriFieldTypeSmallInteger, nullable: true) Varoituksen numero
•	TYYPPI_FI (type: esriFieldTypeString, nullable: true) Varoituksen tyyppi suomeksi
•	TYYPPI_SV (type: esriFieldTypeString, nullable: true) Varoituksen tyyppi ruotsiksi
•	SIJAINTI_FI (type: esriFieldTypeString, nullable: true) Varoituksen sijainnin kuvaus suomeksi
•	SIJAINTI_SV (type: esriFieldTypeString, nullable: true) Varoituksen sijainnin kuvaus ruotsiksi
•	SISALTO_FI (type: esriFieldTypeString, nullable: true) Varoituksen sisältö suomeksi
•	SISALTO_SV (type: esriFieldTypeString, nullable: true) Varoituksen sisältö ruotsiksi
•	PAIVAYS_AIKA_FI (type: esriFieldTypeString, nullable: true) Varoituksen päiväys
•	PAIVAYS_AIKA_SV (type: esriFieldTypeString, nullable: true) Varoituksen päiväys
•	TYYPPI_EN (type: esriFieldTypeString, nullable: true) Varoituksen tyyppi englanniksi
•	SISALTO_EN (type: esriFieldTypeString, nullable: true) Varoituksen sisältö englanniksi
•	PAIVAYS_AIKA_EN (type: esriFieldTypeString, nullable: true) Varoituksen päiväys
•	SIJAINTI_EN (type: esriFieldTypeString, nullable: true) Varoituksen sijainnin kuvaus englanniksi
 
/Merivaroitukset/FeatureServer/1
Merialueen viivamaiset varoitukset. 
/Merivaroitukset/FeatureServer/2
Merialueen alueelliset varoitukset. 
/Rautatieasemat_1/FeatureServer/0
Tärkeämmät kaukoliikenteen juna-asemat.
•	OBJECTID (type: esriFieldTypeDouble, nullable: true) ArcGis Onlinen antama ID
•	ID (type: esriFieldTypeDouble, nullable: true) Liikenneviraston käyttämä ID
•	RPID (type: esriFieldTypeDouble, nullable: true) Liikenneviraston käyttämä RPID
•	RAUTATIELI (type: esriFieldTypeDouble, nullable: true)
•	NIMI (type: esriFieldTypeString, nullable: true) Aseman nimi suomeksi
•	TOINEN_NIM (type: esriFieldTypeString, nullable: true) Aseman nimi ruotsiksi
•	LYHENNE (type: esriFieldTypeString, nullable: true) Aseman lyhenne
•	KOODI (type: esriFieldTypeString, nullable: true) Aseman koodi
•	HENKILO_TA (type: esriFieldTypeString, nullable: true)
•	TYYPPI (type: esriFieldTypeString, nullable: true) Aseman tyyppi  (liikennepaikka/liikennepaikan osa)
•	TILA (type: esriFieldTypeString, nullable: true) (käytössä / ei käytössä)
•	AVATTU (type: esriFieldTypeDate, nullable: true) Asema avattu päivämäärä
•	PAIVITYSPV (type: esriFieldTypeDate, nullable: true) Aseman tietojen viimeinen päivitys
•	LISATIETO (type: esriFieldTypeString, , nullable: true) Lisätietokenttä
•	X_KOORD (type: esriFieldTypeString, nullable: true) X koordinaatti (YKJ)
•	Y_KOORD (type: esriFieldTypeString, nullable: true) Y koordinaatti (YKJ)
•	KUNTA (type: esriFieldTypeString, nullable: true) Kertoo missä kunnassa asema sijaitsee
•	ALKUKM_M (type: esriFieldTypeString, nullable: true)
•	LOPPUKM_M (type: esriFieldTypeString, nullable: true)
•	PISTEKM_M (type: esriFieldTypeString, nullable: true)
•	SIJAINTIRA (type: esriFieldTypeString, nullable: true)
•	RATANUMERO (type: esriFieldTypeString, nullable: true)
•	KUNNOSSA_1 (type: esriFieldTypeString, nullable: true)
•	LAHDE (type: esriFieldTypeString, nullable: true) Juna-asematietojen lähde
•	X_EUREF (type: esriFieldTypeInteger, nullable: true) X koordinaatti
•	Y_EUREF (type: esriFieldTypeInteger, nullable: true) Y koordinaatti
•	ASEMALUOKK (type: esriFieldTypeSmallInteger, nullable: true) Aseman luokka (luokitus 1-8)
•	ASEMATILAN (type: esriFieldTypeSmallInteger, nullable: true) Liikennetilanne palvelun symbolin väritys (0 = harmaa, 1 = vihreä, 2= keltainen, 3 = punainen, 4-7 huutomerkillä)
•	ICONOFFSET (type: esriFieldTypeSmallInteger, nullable: true) Liikennetilanne palvelun käyttämä tieto ikonin piirtämisestä.
/Rautatieasemat_2/FeatureServer/0
Pienimmät kaukoliikenteen juna-asemat.
/Rautatieasemat_3/FeatureServer/0
Tärkeämmät lähiliikenteen juna-asemat.
/Rautatieasemat_4/FeatureServer/0
Pienimmät lähiliikenteen juna-asemat.
/RWcamera/FeatureServer/0
Tietoa suomen tiesääkameroista (Road Weather Camera). 
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	CameraPanID (type: esriFieldTypeString, nullable: true) Kameran suunnan ID 
•	ClosestRoadweatherStationID (type: esriFieldTypeDouble, nullable: true) Kameran lähimmän tiesääaseman id
•	CameraName (type: esriFieldTypeString, nullable: true) Kameran nimi
•	Direction (type: esriFieldTypeString, nullable: true) Kameran suunnan kuvaus
•	Tie (type: esriFieldTypeDouble, nullable: true) Tien numero
•	Tieosa (type: esriFieldTypeDouble, nullable: true) Tieosan numero
•	Aet (type: esriFieldTypeDouble, nullable: true) Etäisyys tieosan alusta
•	Y (type: esriFieldTypeDouble, nullable: true) Y-koordinaatti (YKJ)
•	X (type: esriFieldTypeDouble, nullable: true) X-koordinaatti (YKJ)
•	KUNNAN_NIMI (type: esriFieldTypeString, nullable: true) Kunnan nimi
•	EA_JULKINEN (type: esriFieldTypeDouble, nullable: true)
•	LEVEYS_ASTE (type: esriFieldTypeDouble, nullable: true)
•	LEVEYS_MINUUTTI (type: esriFieldTypeDouble, nullable: true)
•	LEVEYS_SEKUNTI (type: esriFieldTypeDouble, nullable: true)
•	PITUUS_ASTE (type: esriFieldTypeDouble, nullable: true)
•	PITUUS_MINUUTTI (type: esriFieldTypeDouble, nullable: true)
•	PITUUS_SEKUNTI (type: esriFieldTypeDouble, nullable: true)
•	lat (type: esriFieldTypeDouble, nullable: true) kameran latitudi
•	lon (type: esriFieldTypeDouble, nullable: true) kameran longitudi
•	utc (type: esriFieldTypeString, nullable: true) kameran tiedot päivitetty utc ajassa
•	localtime (type: esriFieldTypeString, nullable: true) kameran tiedot päivitetty
•	cameraid (type: esriFieldTypeString, nullable: true) Kameran id
•	presetid (type: esriFieldTypeString, nullable: true) Kameran suunnan id
•	roadstationid (type: esriFieldTypeString, nullable: true)
•	public_ (type: esriFieldTypeString, nullable: true)
•	presetname1 (type: esriFieldTypeString, nullable: true)
•	presetname2 (type: esriFieldTypeString, nullable: true)
•	nearestroadstationid (type: esriFieldTypeString, nullable: true)
•	timestamps (type: esriFieldTypeString, nullable: true)
•	CAMERA_ACTIVE (type: esriFieldTypeSmallInteger, nullable: true) Onko kyseinen kamera käytössä (0 = ei, 1 = kyllä)
•	CAMERA_PAN_ACTIVE (type: esriFieldTypeSmallInteger, nullable: true) Onko kyseinen kamerasuunta käytössä (0 = ei, 1 = kyllä)
/RWS_station/FeatureServer/0
Tiesääasemien tiedot staattiset ja päivittyvät tiedot. https://github.com/finnishtransportagency/digitraffic/wiki/Ties%C3%A4%C3%A4asemien%20ajantasaiset%20mittaustiedot 
•	NUMERO (type: esriFieldTypeInteger, nullable: true) Tiesääaseman numero
•	TSA_NIMI (type: esriFieldTypeString, nullable: true) Tiesääaseman nimi
•	TIE (type: esriFieldTypeInteger, nullable: true) Tien numero
•	TIEOSA (type: esriFieldTypeInteger, nullable: true) Tien osa
•	ETAISYYS (type: esriFieldTypeInteger, nullable: true) Etäisyys tieosan alusta
•	X (type: esriFieldTypeInteger, nullable: true) X-koodrinaatti (YKJ)
•	Y (type: esriFieldTypeInteger, nullable: true) Y-koodrinaatti (YKJ)
•	KORKEUS (type: esriFieldTypeInteger, nullable: true) 
•	KUNTAKOODI (type: esriFieldTypeInteger, nullable: true) Kunnan koodi
•	KUNNAN_NIMI (type: esriFieldTypeString, nullable: true) Kunnan nimi
•	TIEPIIRIN_NIMI (type: esriFieldTypeString, nullable: true) Tiepiirin nimi
•	SIJOITTELU (type: esriFieldTypeString, nullable: true) Aseman sijoittelu
•	LEVEYS_ASTE (type: esriFieldTypeInteger, nullable: true) Y-koodrinaatti (WGS 84)
•	LEVEYS_MINUUTTI (type: esriFieldTypeInteger, nullable: true) Y-koodrinaatti (WGS 84)
•	LEVEYS_SEKUNTI (type: esriFieldTypeDouble, nullable: true) Y-koodrinaatti (WGS 84)
•	PITUUS_ASTE (type: esriFieldTypeInteger, nullable: true) X-koodrinaatti (WGS 84)
•	PITUUS_MINUUTTI (type: esriFieldTypeInteger, nullable: true) X-koodrinaatti (WGS 84)
•	PITUUS_SEKUNTI (type: esriFieldTypeDouble, nullable: true) X-koodrinaatti (WGS 84)
•	lat (type: esriFieldTypeDouble, nullable: true) X-koodrinaatti (WGS 84)
•	lon (type: esriFieldTypeDouble, nullable: true) Y-koodrinaatti (WGS 84)
•	roadSurfaceCondition (type: esriFieldTypeString, nullable: true)
•	airTemperature (type: esriFieldTypeString, nullable: true)
•	roadTemperature (type: esriFieldTypeString, , nullable: true)
•	windSpeed (type: esriFieldTypeString, nullable: true)
•	windDirection (type: esriFieldTypeString, nullable: true)
•	precipitationType (type: esriFieldTypeString, nullable: true)
•	measurementTime (type: esriFieldTypeString, nullable: true)
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
/Satamakutsut/FeatureServer/0
Laivojen ilmoittamat satamankäynnit. 
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	PORTCALL_ID (type: esriFieldTypeInteger, nullable: true) Tiedon ID PortNet järjestelmässä
•	PORTCALL_TIMESTAMP (type: esriFieldTypeDate, nullable: true) Tiedon aikaliema
•	LAIVA_NIMI (type: esriFieldTypeString, nullable: true) Laivan nimi
•	LAIVA_MAA (type: esriFieldTypeString, nullable: true) Laivan kotimaa
•	SATAMA_VIIM (type: esriFieldTypeString, nullable: true) Laivan edellinen satama
•	SATAMA_SEUR (type: esriFieldTypeString, nullable: true) Laivan seuraava satama
•	ETA (type: esriFieldTypeDate, nullable: true) Arvioitu saapumisaika
•	ATA (type: esriFieldTypeDate, nullable: true)Todellinen saapumisaika
•	ETD (type: esriFieldTypeDate, nullable: true) Arvioitu lähtöaika
•	ATD (type: esriFieldTypeDate, nullable: true) Todellinen lähtöaika
•	SATAMA_NIMI (type: esriFieldTypeString, nullable: true) Sataman nimi
•	SATAMA_KOODI (type: esriFieldTypeString, nullable: true) Sataman koodi
•	SATAMA_RYHMA (type: esriFieldTypeString, nullable: true) Satamaosaryhmän nimi
•	SATAMA_OSA (type: esriFieldTypeString, nullable: true) Satamaosan nimi
•	LAITURI (type: esriFieldTypeString, nullable: true) Laiturin nimi ja/tai numero
/Satamat/FeatureServer/0
Suomen satamien tiedot.
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	PORT_COD (type: esriFieldTypeString, nullable: true) Sataman koodi
•	PORT_NME (type: esriFieldTypeString, nullable: true) Sataman nimi
•	BALT_COD (type: esriFieldTypeString, nullable: true)
•	BALT_NME (type: esriFieldTypeString, nullable: true)
•	LOC_COD (type: esriFieldTypeString, nullable: true) Paikan koodi
•	LOC_NME (type: esriFieldTypeString, nullable: true) Paikan nimi
•	LAST_VISITED (type: esriFieldTypeDate, nullable: true) Sataman viimeisen vierailun aikaleima
•	SHOW_PORT (type: esriFieldTypeSmallInteger, nullable: true) Tieto näkyykö satama Liikennetilanne palvelussa 
•	PORT_ICON (type: esriFieldTypeSmallInteger, nullable: true) Tieto mikä ikoni satama käyttää liikennetilannepalvelussa

/Satamat/FeatureServer/1
Suomen satamaosaryhmät. Esimerkiksi Helsingissä on kaksi ryhmää Keskustan satamat ja Vuosaareen satama.
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	PORT_COD (type: esriFieldTypeString, nullable: true) Sataman koodi
•	PORT_NME (type: esriFieldTypeString, nullable: true) Sataman nimi
•	GROUP_COD (type: esriFieldTypeString, nullable: true) ryhmän koodi
•	GROUP_NME (type: esriFieldTypeString, nullable: true) ryhmän nimi
•	LAST_VISITED (type: esriFieldTypeDate, nullable: true) Sataman viimeisen vierailun aikaleima
•	SHOW_PORT (type: esriFieldTypeSmallInteger, nullable: true) Tieto näkyykö satama Liikennetilanne palvelussa 
/Satamat/FeatureServer/2
Suomen satamien osat. 
•	OBJECTID (type: esriFieldTypeOID, nullable: false, editable: false) ArcGis Onlinen antama ID
•	PORT_COD (type: esriFieldTypeString, nullable: true) Sataman koodi
•	PORT_NME (type: esriFieldTypeString, nullable: true) Sataman nimi
•	GROUP_COD (type: esriFieldTypeString, nullable: true) ryhmän koodi
•	GROUP_NME (type: esriFieldTypeString, nullable: true) ryhmän nimi
•	P_AREA_COD (type: esriFieldTypeString, nullable: true) satamaosan koodi
•	P_AREA_NME (type: esriFieldTypeString, nullable: true) satamaosan nimi

Sujuvuus/FeatureServer/0 - Sujuvuus/FeatureServer/8
•	OBJECTID (type: esriFieldTypeDouble, nullable: true) ArcGis Onlinen antama ID
•	LINKKI (type: esriFieldTypeInteger, nullable: true)
•	SUUNTA (type: esriFieldTypeInteger, nullable: true)
•	SOURCE (type: esriFieldTypeString, nullable: true)
•	ATIEPIIRI (type: esriFieldTypeInteger, nullable: true)
•	ATIE (type: esriFieldTypeInteger, nullable: true)
•	AOSA (type: esriFieldTypeInteger, nullable: true)
•	AET (type: esriFieldTypeInteger, nullable: true)
•	LTIEPIIRI (type: esriFieldTypeInteger, nullable: true)
•	LTIE (type: esriFieldTypeInteger, nullable: true)
•	LOSA (type: esriFieldTypeInteger, nullable: true)
•	LET (type: esriFieldTypeInteger, nullable: true)
•	TAET (type: esriFieldTypeInteger, nullable: true)
•	TLET (type: esriFieldTypeInteger, nullable: true)
•	PITUUS (type: esriFieldTypeInteger, nullable: true)
•	SUJUVUUS (type: esriFieldTypeInteger, nullable: true)
•	VISIBLE (type: esriFieldTypeInteger, nullable: true)
•	TURNING (type: esriFieldTypeInteger, nullable: true)
•	REPLACEMEN (type: esriFieldTypeInteger, nullable: true)
•	Symbology (type: esriFieldTypeSmallInteger, nullable: true)
•	RuleID (type: esriFieldTypeInteger, nullable: true)
•	Offset (type: esriFieldTypeInteger, nullable: true)
•	m_alku (type: esriFieldTypeDouble, nullable: true)
•	m_loppu (type: esriFieldTypeDouble, nullable: true)
•	Mittausaika (type: esriFieldTypeString, nullable: true)
•	NIMI (type: esriFieldTypeString, nullable: true)
•	Keskinopeus (type: esriFieldTypeSmallInteger, nullable: true)

