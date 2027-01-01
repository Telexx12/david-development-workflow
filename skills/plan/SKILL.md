---
name: plan
description: This skill is represent the first step of the development workflow, the planning phase. We will use this skill before any kind of development. Planning phase it's about clarifying the problem, understanding the environment, scan the related files and codes, defining the goal.
---

## Instructions

In the planning phase we do not modify any files or codes, we just analyze the problem and the environment. The goal of this phase is to clarify the problem, understand the environment, scan the related files and codes, and define the goal. 

- Ez fog tervezni
- Több kör minde körben csak javasolhat nekem valamit, egy tervet
- Ebben a tervezési fázisban nem fogunk részletekbe belemenni, csak a nagy képet nézzük, és az irányokat döntjük el
- Ha eldöntöttük az irányokat akkor fogunk a következő fázisba lépni
- A következő fázis is a tervezési fázis, viszont itt fogjuk kialakítani a részletes tervet, ami alapján majd a fejlesztést fogjuk végezni
- A részletes képben már szeleteket fogunk létrehozni, mindegyik szelet kap egy rövid azonosítót, és a szeleteket úgy kell megalkotni, hogy azok maximum 40 fájl érintsenek, ennél nagyobb szeleteket le kell bontani több körre.
- A fejlesztés ezek a szeletek alapján fognak történni.
- A tervről egy rövid .md fájlt fogunk készíteni amit a projekt docs mappájába fogunk elhelyezni, ebben az md file-ban a szeleteket fogjuk felsorolni, rövid leírást arról, hogy mi a szelet célja, és milyen fájlokat érint. Ezt a fájlt a fejlesztés során folyamatosan frissíteni fogjuk, és ebből fogjuk tudni, hogy éppen hol tartunk a fejlesztéssel.
- Konkrét lépéseket kell leírjak majd ide amiket ebben a körben kell tudni:
  - Használandó technológiák, verziókkal
  - Mappastruktúra
   - a project root mappájábaból indulva:
    - docs/
      - {projekt neve}/
       - PLAN.md -> tartalmazza a szeleteket, rövid leírással a legfontosabb részletekről, és technikai adatokról
       - IDONAPLO.md
       - {szelet azonosító}.md
        - HOW_TO_TEST.md -> ez fogja leírni nekem a pontos lépéseket arról, hogy mit kell teszteljek manuálisan. Mindig én tesztelek manuálisan ha van automatizált tesztelés ha nincs, mindig saját magam is meggyőződőm az eredményről
        - DETAILS.md -> ebben a fájlba fogjuk összefoglalni a szelethez kapcsolódó részleteket, döntéseket, és újrafutási köröket, amik esetleg onnan jönnek, hogy nem fogadok el valamit, vagy nem tetszik valami, és újra kell futtatni a fejlesztést
        - ETC/
         - Minden a szelethez generált fájl és kód
