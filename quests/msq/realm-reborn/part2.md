---
layout: quest-table
expansion: A Realm Reborn
partNo: 2
partChapterNo: 1
title: A Realm Reborn - Part 2
permalink: /quests/msq/realm-reborn/part2
links:
  previous: /quests
  next: /quests/msq/realm-reborn/part3
quests:
  - name: It's Probably Pirates
    level: 15
    rowId: 65781
    questId: ManSea203_00245
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Limsa Lominsa Upper Decks
      coords: (11.6, 11.1)
      name: Baderon
    steps:
      - location: Limsa Lominsa Lower Decks
        coords: (7.4, 15.4)
        name: Speak with V'mellpa.
      - location: Western La Noscea
        coords: (28.6, 24.2)
        name: Speak with the seasoned adventurer at the Hall of the Novice.
      - location: Western La Noscea
        coords: (28.2, 21.8)
        name: Speak with the Yellowjacket at the entrance to Sastasha.
      - location: Sastasha
        coords: (4.9, 17.4)
        name: Enter Sastasha.
      - location: Limsa Lominsa Upper Decks
        coords: (11.6, 11.1)
        name: Speak with Baderon at the Drowning Wench.
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - name: Sastasha
        type: dungeon
        levelRequired: 15
        levelSync: 18
        ilevelRequired: 0
        ilevelSync: 0
    requires:
      - name: Call of the Sea
        level: 14
        rowId: 66209
        questId: SubFst102_00673
        genre: Seventh Umbral Era
        icon: '71000'
    rewards:
      xp:
        factor: 400
        paramGrowId: '15'
        avg: 5760
      gil: 668
    partQuestNo: 1
  - name: Call of the Forest
    level: 15
    rowId: 66212
    questId: SubSea150_00676
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Limsa Lominsa Upper Decks
      coords: (11.6, 11.1)
      name: Baderon
    steps:
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Speak with Miounne at the Carline Canopy in Gridania.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '15'
        avg: 5760
      gil: 239
      items:
        - item:
            name: Hi-Potion
            id: '4552'
            icon: '20602'
            ilvl: '25'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Ether
            id: '4555'
            icon: '20621'
            ilvl: '15'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
    partQuestNo: 2
  - name: Fire in the Gloom
    level: 16
    rowId: 66213
    questId: ManFst204_00677
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (11.7, 13.5)
      name: Mother Miounne
    steps:
      - location: Central Shroud
        coords: (19.1, 28.2)
        name: "Speak with the Quiverman at the entrance to the Tam\u2013Tara Deepcroft."
      - location: The Tam-Tara Deepcroft
        coords: (6.7, 7.5)
        name: "Enter the Tam\u2013Tara Deepcroft."
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Report to Miounne.
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - name: "the Tam\u2013Tara Deepcroft"
        type: dungeon
        levelRequired: 16
        levelSync: 19
        ilevelRequired: 0
        ilevelSync: 0
    rewards:
      xp:
        factor: 400
        paramGrowId: '16'
        avg: 6000
      items:
        - item:
            name: Hi-Potion
            id: '4552'
            icon: '20602'
            ilvl: '25'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Ether
            id: '4555'
            icon: '20621'
            ilvl: '15'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
    partQuestNo: 3
  - name: Call of the Desert
    level: 16
    rowId: 66214
    questId: SubFst103_00678
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (11.7, 13.5)
      name: Mother Miounne
    steps:
      - location: Ul'dah - Steps of Nald
        coords: (11.6, 9.6)
        name: Speak with Momodi at the Quicksand in Ul'dah.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '16'
        avg: 6000
      gil: 197
    partQuestNo: 4
  - name: Into a Copper Hell
    level: 17
    rowId: 66196
    questId: ManFst205_00660
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Ul'dah - Steps of Nald
      coords: (11.6, 9.6)
      name: Momodi
    steps:
      - location: Ul'dah - Steps of Nald
        coords: (11.7, 9.5)
        name: Speak with Painted Mesa.
      - location: Western Thanalan
        coords: (28.0, 16.8)
        name: Speak with the Stone Torch before Copperbell Mines.
      - location: Copperbell Mines
        coords: (9.3, 11.4)
        name: Enter Copperbell Mines.
      - location: Ul'dah - Steps of Nald
        coords: (11.7, 9.5)
        name: Report to Painted Mesa.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 21
      timeLimit: 30
      id: '44'
    unlocks:
      - name: Copperbell Mines
        type: dungeon
        levelRequired: 17
        levelSync: 20
        ilevelRequired: 0
        ilevelSync: 0
    rewards:
      xp:
        factor: 400
        paramGrowId: '17'
        avg: 6240
      gil: 848
      items:
        - item:
            name: Hi-Potion
            id: '4552'
            icon: '20602'
            ilvl: '25'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Ether
            id: '4555'
            icon: '20621'
            ilvl: '15'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
    partQuestNo: 5
  - name: The Scions of the Seventh Dawn
    level: 17
    rowId: 66045
    questId: ManFst206_00509
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Ul'dah - Steps of Nald
      coords: (11.6, 9.6)
      name: Momodi
    steps:
      - location: Western Thanalan
        coords: (11.6, 13.8)
        name: Go to the Waking Sands in Vesper Bay.
      - location: The Waking Sands
        coords: (6.5, 6.0)
        name: Speak with the Scion of the Seventh Dawn.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '17'
        avg: 6240
      items:
        - item:
            name: Vesper Bay Aetheryte Ticket
            id: '30362'
            icon: '25918'
            ilvl: '1'
            level: '1'
            category:
              id: '63'
              name: Other
              icon: '60159'
          count: 40
      optional:
        - item:
            name: Decorated Bronze Mitt Gauntlets
            id: '3550'
            icon: '48318'
            ilvl: '17'
            level: '17'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
        - item:
            name: Goatskin Mitts
            id: '3552'
            icon: '44068'
            ilvl: '17'
            level: '17'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
        - item:
            name: Hard Leather Ringbands
            id: '3547'
            icon: '48239'
            ilvl: '16'
            level: '16'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
        - item:
            name: Allagan Bronze Piece
            id: '5824'
            icon: '26001'
            ilvl: '15'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 3
    partQuestNo: 6
  - name: A Wild Rose by Any Other Name
    level: 17
    rowId: 66046
    questId: ManFst207_00510
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: Minfilia
    steps:
      - location: The Waking Sands
        coords: (6.7, 6.2)
        name: Speak with Thancred.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Speak with Isembard at Camp Drybone.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '17'
        avg: 6240
      gil: 203
      items:
        - item:
            name: Glamour Dispeller
            id: '7621'
            icon: '26228'
            ilvl: '30'
            level: '1'
            category:
              id: '60'
              name: Catalyst
              icon: '60152'
          count: 1
    partQuestNo: 7
  - name: Unsolved Mystery
    level: 17
    rowId: 66154
    questId: SubWil110_00618
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (14.8, 26.3)
        name: Retrieve ripe corpses.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Deliver the corpses to Isembard at Camp Drybone.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '17'
        avg: 6240
      gil: 235
    partQuestNo: 8
  - name: What Poor People Think
    level: 18
    rowId: 66155
    questId: SubWil111_00619
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (13.9, 24.7)
        name: Deliver Isembard's note to Ungust.
      - location: Eastern Thanalan
        coords: (14.0, 23.4)
        name: Speak with the commonfolk.
      - location: Eastern Thanalan
        coords: (13.9, 24.7)
        name: Speak with Ungust.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Report to Isembard.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '18'
        avg: 6480
      gil: 209
      optional:
        - item:
            name: Goatskin Pot Helm
            id: '2697'
            icon: '40016'
            ilvl: '18'
            level: '18'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
        - item:
            name: Brass Circlet (Sunstone)
            id: '2685'
            icon: '40582'
            ilvl: '18'
            level: '18'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
        - item:
            name: Allagan Bronze Piece
            id: '5824'
            icon: '26001'
            ilvl: '15'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 2
    partQuestNo: 9
  - name: A Proper Burial
    level: 18
    rowId: 66156
    questId: SubWil112_00620
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (11.0, 21.8)
        name: Speak with Marques outside the Church of Saint Adama Landama.
      - location: Eastern Thanalan
        coords: (10.6, 22.4)
        name: Lay the embalmed corpse at the gravesite.
      - location: Eastern Thanalan
        coords: (10.6, 22.4)
        name: Bury the embalmed corpse.
      - location: Eastern Thanalan
        coords: (11.0, 21.8)
        name: Report back to Marques.
      - location: Eastern Thanalan
        coords: (11.3, 21.4)
        name: Speak with Sister Ourcen.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Speak with Isembard at Camp Drybone.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '18'
        avg: 6480
      optional:
        - item:
            name: Cotton Acton
            id: '3039'
            icon: '43014'
            ilvl: '18'
            level: '18'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '6'
            name: Soot Black
            color: '2828579'
        - item:
            name: Altered Cotton Dalmatica
            id: '27666'
            icon: '42657'
            ilvl: '18'
            level: '18'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '67'
            name: Woad Blue
            color: '3094609'
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 5
    partQuestNo: 10
  - name: For the Children
    level: 19
    rowId: 66157
    questId: SubWil113_00621
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (10.5, 16.1)
        name: Speak with the uncombed urchin in the Golden Bazaar.
      - location: Eastern Thanalan
        coords: (13.1, 15.8)
        name: Save Sister Ourcen.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Report to Isembard at Camp Drybone.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '19'
        avg: 6720
      gil: 250
      optional:
        - item:
            name: Cotton Trousers
            id: '3332'
            icon: '45019'
            ilvl: '17'
            level: '17'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
        - item:
            name: Cotton Breeches
            id: '3334'
            icon: '45038'
            ilvl: '19'
            level: '19'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
        - item:
            name: Allagan Bronze Piece
            id: '5824'
            icon: '26001'
            ilvl: '15'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 4
    partQuestNo: 11
  - name: Amalj'aa Wrong Places
    level: 19
    rowId: 66158
    questId: SubWil114_00622
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (17.4, 28.0)
        name: Speak with Thancred.
      - location: Eastern Thanalan
        coords: (19.7, 27.1)
        name: Search for a clue in the Amalj'aa encampment.
      - location: Eastern Thanalan
        coords: (17.4, 28.0)
        name: Show the queer leaflet to Thancred.
      - location: Eastern Thanalan
        coords: (12.5, 23.3)
        name: Show the queer leaflet to Sister Ourcen.
      - location: Eastern Thanalan
        coords: (12.6, 23.3)
        name: Speak with Thancred.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Speak with Isembard.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '19'
        avg: 6720
      gil: 238
      optional:
        - item:
            name: Goatskin Leggings
            id: '3784'
            icon: '46163'
            ilvl: '17'
            level: '17'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
        - item:
            name: Padded Leather Duckbills
            id: '3788'
            icon: '46112'
            ilvl: '19'
            level: '19'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 12
  - name: Dressed to Deceive
    level: 19
    rowId: 66110
    questId: SubWil129_00574
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Eastern Thanalan
      coords: (13.9, 23.6)
      name: Isembard
    steps:
      - location: Eastern Thanalan
        coords: (14.1, 24.3)
        name: Speak with the locals while garbed in a weathered shepherd's tunic and
          a pair of weathered shepherd's slops.
      - location: Eastern Thanalan
        coords: (13.9, 23.6)
        name: Speak with Thancred.
      - location: Eastern Thanalan
        coords: (17.0, 25.5)
        name: Speak with Thancred while garbed in a weathered shepherd's tunic and
          a pair of weathered shepherd's slops.
      - location: The Waking Sands
        coords: (6.9, 6.1)
        name: Speak with Minfilia at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '19'
        avg: 6720
      gil: 453
    partQuestNo: 13
  - name: Life, Materia and Everything
    level: 19
    rowId: 65808
    questId: ManFst208_00272
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: Minfilia
    steps:
      - location: Central Thanalan
        coords: (23.8, 13.6)
        name: Present Minfilia's dagger to Mutamix at the Bonfire.
      - location: The Waking Sands
        coords: (6.9, 6.1)
        name: Deliver the materia-enhanced dagger to Minfilia.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '19'
        avg: 6720
      gil: 215
      items:
        - item:
            name: Level 18 Weapon Coffer
            id: '31329'
            icon: '26557'
            ilvl: '1'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 14
  - name: Lord of the Inferno
    level: 20
    rowId: 65879
    questId: ManFst209_00343
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: Minfilia
    steps:
      - location: Eastern Thanalan
        coords: (14.2, 24.4)
        name: Report to the flame sergeant at Camp Drybone.
      - location: Eastern Thanalan
        coords: (14.3, 16.6)
        name: Lie in wait at the Invisible City.
      - location: Southern Thanalan
        coords: (20.2, 10.3)
        name: Speak with the flame sergeant.
      - location: Bowl of Embers
        coords: (6.1, 6.1)
        name: Confront Ifrit in the Bowl of Embers.
      - location: Eastern Thanalan
        coords: (14.0, 24.5)
        name: Speak with Thancred at Camp Drybone.
      - location: The Waking Sands
        coords: (6.5, 6.0)
        name: Report to the Scion of the Seventh Dawn at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 24
      timeLimit: 30
      id: '45'
    unlocks:
      - name: the Bowl of Embers
        type: trial
        levelRequired: 20
        levelSync: 22
        ilevelRequired: 0
        ilevelSync: 0
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1245
      items:
        - item:
            name: Dawn Wristguards
            id: '4102'
            icon: '55641'
            ilvl: '18'
            level: '18'
            category:
              id: '42'
              name: Bracelets
              icon: '60134'
          count: 1
    partQuestNo: 15
  - name: A Hero in the Making
    level: 20
    rowId: 66047
    questId: ManFst300_00511
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: Minfilia
    steps:
      - location: Western Thanalan
        coords: (11.6, 13.8)
        name: Speak with Tataru.
      - location: Old Gridania
        coords: (10.2, 8.9)
        name: Attend the remembrance service at Mih Khetto's Amphitheatre in Gridania.
      - location: Ul'dah - Steps of Thal
        coords: (11.1, 11.6)
        name: Attend the remembrance service at the Royal Promenade in Ul'dah.
      - location: Limsa Lominsa Lower Decks
        coords: (11.4, 10.9)
        name: Attend the remembrance service at the Stateroom in Limsa Lominsa.
      - location: The Waking Sands
        coords: (6.9, 6.1)
        name: Report to Minfilia at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 968
    partQuestNo: 16
  - name: The Company You Keep (Twin Adder)
    nonsequential: true
    level: 20
    rowId: 66216
    questId: ManFst302_00680
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: serpent officer
    steps:
      - location: New Gridania
        coords: (9.8, 11.0)
        name: Speak with the personnel officer at the Adders' Nest.
      - location: East Shroud
        coords: (22.1, 31.0)
        name: Head southeast of Nine Ivies and determine the fate of the airship and
          its crew.
      - location: New Gridania
        coords: (9.8, 11.0)
        name: Speak with the personnel officer at the Adders' Nest.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 24
      timeLimit: 30
      id: '46'
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      items:
        - item:
            name: Standard Spectrum Dye
            id: '52254'
            icon: '22811'
            ilvl: '1'
            level: '1'
            category:
              id: '55'
              name: Dye
              icon: '60147'
          count: 3
  - name: Wood's Will Be Done
    nonsequential: true
    level: 20
    rowId: 66219
    questId: ManFst303_00683
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (9.8, 11.0)
      name: serpent personnel officer
    steps:
      - location: The Waking Sands
        coords: (6.5, 6.0)
        name: Speak with the Scion of the Seventh Dawn at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1025
      currency:
        item:
          id: '21'
          name: Serpent Seal
          plural: Serpent Seals
          icon: '65005'
        count: 300
  - name: My Little Chocobo (Twin Adder)
    level: 20
    rowId: 66236
    questId: SubFst120_00700
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71140'
    issuer:
      location: New Gridania
      coords: (9.7, 11.1)
      name: Vorsaile Heuloix
    steps:
      - location: New Gridania
        coords: (11.8, 12.6)
        name: Present a Serpent Chocobo Issuance to Cingur.
      - location: New Gridania
        coords: (11.9, 12.6)
        name: Name your chocobo.
      - location: New Gridania
        coords: (11.8, 12.6)
        name: Speak with Cingur.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 100
        paramGrowId: '20'
        avg: 1740
      items:
        - item:
            name: Chocobo Whistle
            id: '6001'
            icon: '26012'
            ilvl: '1'
            level: '1'
            category:
              id: '63'
              name: Other
              icon: '60159'
          count: 1
  - name: The Company You Keep (Maelstrom)
    nonsequential: true
    level: 20
    rowId: 66217
    questId: ManSea302_00681
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.8, 6.2)
      name: storm officer
    steps:
      - location: Limsa Lominsa Upper Decks
        coords: (13.1, 12.7)
        name: Speak with the personnel officer at Maelstrom Command.
      - location: Lower La Noscea
        coords: (29.2, 14.5)
        name: Head to Cedarwood and determine the fate of the airship and its crew.
      - location: Limsa Lominsa Upper Decks
        coords: (13.1, 12.7)
        name: Speak with the personnel officer at Maelstrom Command.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 24
      timeLimit: 30
      id: '48'
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      items:
        - item:
            name: Standard Spectrum Dye
            id: '52254'
            icon: '22811'
            ilvl: '1'
            level: '1'
            category:
              id: '55'
              name: Dye
              icon: '60147'
          count: 3
  - name: Till Sea Swallows All
    nonsequential: true
    level: 20
    rowId: 66220
    questId: ManSea303_00684
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Limsa Lominsa Upper Decks
      coords: (13.1, 12.7)
      name: storm personnel officer
    steps:
      - location: The Waking Sands
        coords: (6.5, 6.0)
        name: Speak with the Scion of the Seventh Dawn at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1025
      currency:
        item:
          id: '20'
          name: Storm Seal
          plural: Storm Seals
          icon: '65004'
        count: 300
  - name: My Little Chocobo (Maelstrom)
    nonsequential: true
    level: 20
    rowId: 66237
    questId: SubSea910_00701
    genre:
      id: '112'
      name: La Noscean Sidequests
    icon: '71140'
    issuer:
      location: Limsa Lominsa Upper Decks
      coords: (13.2, 12.8)
      name: R'ashaht Rhiki
    steps:
      - location: Limsa Lominsa Lower Decks
        coords: (12.1, 11.0)
        name: Present a Storm Chocobo Issuance to Fraegeim.
      - location: Limsa Lominsa Lower Decks
        coords: (12.2, 11.1)
        name: Name your chocobo.
      - location: Limsa Lominsa Lower Decks
        coords: (12.1, 11.0)
        name: Speak with Fraegeim.
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - id: 590
        name: My Little Chocobo
        type: achievement
    rewards:
      xp:
        factor: 100
        paramGrowId: '20'
        avg: 1740
      items:
        - item:
            name: Chocobo Whistle
            id: '6001'
            icon: '26012'
            ilvl: '1'
            level: '1'
            category:
              id: '63'
              name: Other
              icon: '60159'
          count: 1
  - name: The Company You Keep (Immortal Flames)
    nonsequential: true
    level: 20
    rowId: 66218
    questId: ManWil302_00682
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.8, 6.2)
      name: flame officer
    steps:
      - location: Ul'dah - Steps of Nald
        coords: (8.3, 9.1)
        name: Speak with the personnel officer at the Hall of Flames.
      - location: Western Thanalan
        coords: (24.7, 20.5)
        name: Head to Horizon's Edge and determine the fate of the airship and its
          crew.
      - location: Ul'dah - Steps of Nald
        coords: (8.3, 9.1)
        name: Speak with the personnel officer at the Hall of Flames.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 24
      timeLimit: 30
      id: '47'
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      items:
        - item:
            name: Standard Spectrum Dye
            id: '52254'
            icon: '22811'
            ilvl: '1'
            level: '1'
            category:
              id: '55'
              name: Dye
              icon: '60147'
          count: 3
  - name: For Coin and Country
    nonsequential: true
    level: 20
    rowId: 66221
    questId: ManWil303_00685
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Ul'dah - Steps of Nald
      coords: (8.3, 9.1)
      name: flame personnel officer
    steps:
      - location: The Waking Sands
        coords: (6.5, 6.0)
        name: Speak with the Scion of the Seventh Dawn at the Waking Sands.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1025
      currency:
        item:
          id: '22'
          name: Flame Seal
          plural: Flame Seals
          icon: '65006'
        count: 300
  - name: My Little Chocobo (Immortal Flames)
    level: 20
    rowId: 66238
    questId: SubWil160_00702
    genre:
      id: '114'
      name: Ul'dahn Sidequests
    icon: '71140'
    issuer:
      location: Ul'dah - Steps of Nald
      coords: (8.4, 8.9)
      name: Swift
    steps:
      - location: Ul'dah - Steps of Nald
        coords: (12.3, 8.3)
        name: Present a Flame Chocobo Issuance to Mimigun.
      - location: Ul'dah - Steps of Nald
        coords: (12.2, 8.4)
        name: Name your chocobo.
      - location: Ul'dah - Steps of Nald
        coords: (12.3, 8.3)
        name: Speak with Mimigun.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 100
        paramGrowId: '20'
        avg: 1740
      items:
        - item:
            name: Chocobo Whistle
            id: '6001'
            icon: '26012'
            ilvl: '1'
            level: '1'
            category:
              id: '63'
              name: Other
              icon: '60159'
          count: 1


  - name: Sylph-management
    level: 20
    rowId: 66049
    questId: ManFst304_00513
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: The Waking Sands
      coords: (6.9, 6.1)
      name: Minfilia
    steps:
      - location: New Gridania
        coords: (9.7, 11.1)
        name: Speak with Vorsaile Heuloix at the Adders' Nest.
    expansion:
      id: '0'
      name: A Realm Reborn
    requires:
      - name: Wood's Will Be Done
        level: 20
        rowId: 66219
        questId: ManFst303_00683
        genre: Seventh Umbral Era
        icon: '71000'
      - name: Till Sea Swallows All
        level: 20
        rowId: 66220
        questId: ManSea303_00684
        genre: Seventh Umbral Era
        icon: '71000'
      - name: For Coin and Country
        level: 20
        rowId: 66221
        questId: ManWil303_00685
        genre: Seventh Umbral Era
        icon: '71000'
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1245
    partQuestNo: 19

  - name: My Feisty Little Chocobo
    nonsequential: true
    level: 30
    rowId: 66698
    questId: SubFst911_01162
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71140'
    issuer:
      location: South Shroud
      coords: (17.1, 28.2)
      name: Docette
    steps:
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Speak with Luquelot at Bentbranch Meadows.
      - location: Central Shroud
        coords: (20.4, 20.7)
        name: Obtain a fresh bunch of gysahl greens.
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Deliver gysahl greens to Luquelot.
      - location: Central Shroud
        coords: (16.1, 20.1)
        name: Dispatch brood ziz with your companion.
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Report to Luquelot.
    expansion:
      id: '0'
      name: A Realm Reborn
    requires:
      - name: My Little Chocobo (Twin Adder)
        level: 20
        rowId: 66236
        questId: SubFst120_00700
        genre: Gridanian Sidequests
        icon: '71140'
      - name: My Little Chocobo (Maelstrom)
        level: 20
        rowId: 66237
        questId: SubSea910_00701
        genre: La Noscean Sidequests
        icon: '71140'
      - name: My Little Chocobo (Immortal Flames)
        level: 20
        rowId: 66238
        questId: SubWil160_00702
        genre: Ul'dahn Sidequests
        icon: '71140'
    rewards:
      xp:
        factor: 100
        paramGrowId: '30'
        avg: 3120



  - name: We Come in Peace
    level: 20
    rowId: 69392
    questId: XxaUsa002_03856
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (9.7, 11.1)
      name: Vorsaile Heuloix
    steps:
      - location: Old Gridania
        coords: (14.2, 6.6)
        name: Speak with Mitainie at Westshore Pier.
      - location: East Shroud
        coords: (16.7, 27.1)
        name: Speak with Amelain at the Hawthorne Hut.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1078
    partQuestNo: 20
  - name: Sylphic Studies
    level: 20
    rowId: 66245
    questId: GaiUsa003_00709
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (16.7, 27.1)
      name: Rolfe Hawthorne
    steps:
      - location: East Shroud
        coords: (16.5, 27.1)
        name: Speak with Ysabel.
      - location: East Shroud
        coords: (17.3, 27.5)
        name: Speak with Blaisette.
      - location: East Shroud
        coords: (17.7, 27.3)
        name: Speak with Monne.
      - location: East Shroud
        coords: (16.7, 27.1)
        name: Report to Rolfe Hawthorne.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1078
    partQuestNo: 21
  - name: First Impressions
    level: 20
    rowId: 66246
    questId: GaiUsa004_00710
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (16.7, 27.1)
      name: Rolfe Hawthorne
    steps:
      - location: East Shroud
        coords: (11.7, 25.0)
        name: Speak with Rosa Hawthorne.
      - location: East Shroud
        coords: (13.7, 25.3)
        name: Use amber syrup on the curious tussock and slay the ochu.
      - location: East Shroud
        coords: (16.7, 27.1)
        name: Present the milkroot to Rolfe Hawthorne.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '20'
        avg: 6960
      gil: 1245
    partQuestNo: 22
  - name: First Contact
    level: 21
    rowId: 66251
    questId: GaiUsa101_00715
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (16.7, 27.1)
      name: Rolfe Hawthorne
    steps:
      - location: East Shroud
        coords: (16.7, 27.1)
        name: Speak with Amelain.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Speak with Komuxio at Little Solace.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Perform a /dance for Komuxio.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Deliver the milkroot and letter to Komuxio.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '21'
        avg: 7200
      gil: 1109
      optional:
        - item:
            name: Weak Silencing Potion
            id: '4576'
            icon: '20684'
            ilvl: '20'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Weak Sleeping Potion
            id: '4577'
            icon: '20683'
            ilvl: '20'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Weak Paralyzing Potion
            id: '4578'
            icon: '20682'
            ilvl: '20'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
    partQuestNo: 23
  - name: Dance Dance Diplomacy
    level: 21
    rowId: 69393
    questId: XxaUsa103_03857
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (21.9, 25.7)
      name: Yda
    steps:
      - location: East Shroud
        coords: (21.4, 25.8)
        name: /dance for the sylphs of Little Solace.
      - location: East Shroud
        coords: (21.9, 25.7)
        name: Report to Yda.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '21'
        avg: 7200
      gil: 1109
    partQuestNo: 24
  - name: Forest Friend
    level: 21
    rowId: 69394
    questId: XxaUsa104_03858
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (21.9, 25.6)
      name: Papalymo
    steps:
      - location: East Shroud
        coords: (22.3, 26.1)
        name: Consult with Imedia.
      - location: East Shroud
        coords: (20.6, 25.8)
        name: Slay a ziz gorlin.
      - location: East Shroud
        coords: (22.2, 30.5)
        name: Slay a gall gnat.
      - location: East Shroud
        coords: (21.7, 28.6)
        name: Obtain brownie brushes.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Report to Komuxio at Little Solace.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '21'
        avg: 7200
      gil: 1285
    partQuestNo: 25
  - name: Presence of the Enemy
    level: 21
    rowId: 66255
    questId: GaiUsa105_00719
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (22.0, 25.7)
      name: Komuxio
    steps:
      - location: East Shroud
        coords: (22.0, 26.3)
        name: Investigate the suspicious presence.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Speak with Komuxio.
      - location: East Shroud
        coords: (19.3, 26.6)
        name: Search for clues in the forest.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Deliver the quartermaster's log to Komuxio.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '21'
        avg: 7200
      gil: 1109
      optional:
        - item:
            name: Hi-Potion
            id: '4552'
            icon: '20602'
            ilvl: '25'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
        - item:
            name: Ether
            id: '4555'
            icon: '20621'
            ilvl: '15'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
    partQuestNo: 26
  - name: Brotherly Love
    level: 22
    rowId: 66260
    questId: GaiUsa201_00724
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (22.0, 25.7)
      name: Komuxio
    steps:
      - location: East Shroud
        coords: (20.0, 25.2)
        name: Speak with Claxio.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Speak with Komuxio.
      - location: East Shroud
        coords: (16.2, 21.2)
        name: Find Claxio.
      - location: East Shroud
        coords: (22.0, 25.7)
        name: Report to Komuxio.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 26
      timeLimit: 30
      id: '57'
    unlocks:
      - name: Middle La Noscea
        type: mountspeed
      - name: Lower La Noscea
        type: mountspeed
      - name: Central Shroud
        type: mountspeed
      - name: East Shroud
        type: mountspeed
      - name: Western Thanalan
        type: mountspeed
      - name: Central Thanalan
        type: mountspeed
    rewards:
      xp:
        factor: 400
        paramGrowId: '22'
        avg: 7440
      gil: 1624
    partQuestNo: 27
  - name: Spirited Away
    level: 22
    rowId: 66261
    questId: GaiUsa202_00725
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (22.0, 25.7)
      name: Komuxio
    steps:
      - location: New Gridania
        coords: (9.7, 11.1)
        name: Speak with Vorsaile Heuloix at the Adders' Nest.
      - location: Central Shroud
        coords: (21.4, 22.3)
        name: Speak with Giah Molkoh at Bentbranch Meadows.
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Speak with Buscarron at Buscarron's Druthers.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '22'
        avg: 7440
      gil: 1140
    partQuestNo: 28
  - name: Druthers House Rules
    level: 22
    rowId: 69395
    questId: XxaUsa203_03859
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: South Shroud
        coords: (18.2, 20.2)
        name: Douse the mead-soaked Midlander with water.
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Report to Buscarron.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '22'
        avg: 7440
      gil: 1109
      items:
        - item:
            name: Chicken Egg
            id: '4772'
            icon: '25252'
            ilvl: '3'
            level: '1'
            category:
              id: '45'
              name: Ingredient
              icon: '60137'
          count: 1
    partQuestNo: 29
  - name: Never Forget
    level: 23
    rowId: 69396
    questId: XxaUsa301_03860
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: Limsa Lominsa Lower Decks
        coords: (5.9, 12.2)
        name: Speak to Baensyng in Hawkers' Alley.
      - location: Limsa Lominsa Lower Decks
        coords: (6.6, 12.2)
        name: Deliver the fresh chicken egg to Kyokyoroon.
      - location: Limsa Lominsa Lower Decks
        coords: (7.4, 15.5)
        name: Speak with Wineburg.
      - location: Western La Noscea
        coords: (27.6, 28.5)
        name: Speak with Ahldfoet in Aleport.
      - location: Upper La Noscea
        coords: (14.8, 24.4)
        name: Deliver the scarlet earring to Teteroon at Memeroon's Trading Post.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '23'
        avg: 7680
      optional:
        - item:
            name: Iron Headgear
            id: '27653'
            icon: '40544'
            ilvl: '23'
            level: '23'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
          stain:
            id: '5'
            name: Charcoal Grey
            color: '4736834'
        - item:
            name: Reinforced Iron Sallet
            id: '2725'
            icon: '40022'
            ilvl: '23'
            level: '23'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
          stain:
            id: '32'
            name: Mole Brown
            color: '6378053'
        - item:
            name: Cotton Sugarloaf Hat
            id: '2719'
            icon: '41130'
            ilvl: '22'
            level: '22'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
          stain:
            id: '36'
            name: Desert Yellow
            color: '14398551'
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 30
  - name: Microbrewing
    level: 23
    rowId: 69397
    questId: XxaUsa302_03861
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Upper La Noscea
      coords: (14.8, 24.4)
      name: Teteroon
    steps:
      - location: Upper La Noscea
        coords: (9.5, 21.3)
        name: Slay coeurl pups and collect coeurl pup whiskers.
      - location: Upper La Noscea
        coords: (14.8, 24.4)
        name: Deliver the coeurl pup whiskers to Teteroon.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '23'
        avg: 7680
      items:
        - item:
            name: Level 21 Weapon Coffer
            id: '31330'
            icon: '26557'
            ilvl: '1'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 31
  - name: Like Fine Wine
    level: 23
    rowId: 66273
    questId: GaiUsa305_00737
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Upper La Noscea
      coords: (14.8, 24.4)
      name: Teteroon
    steps:
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Deliver the Qiqirn firewater to Buscarron at Buscarron's Druthers.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '23'
        avg: 7680
      optional:
        - item:
            name: Iron Scale Fingers
            id: '3574'
            icon: '48377'
            ilvl: '23'
            level: '23'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '5'
            name: Charcoal Grey
            color: '4736834'
        - item:
            name: Cotton Bracers
            id: '3570'
            icon: '44051'
            ilvl: '23'
            level: '23'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '32'
            name: Mole Brown
            color: '6378053'
        - item:
            name: Goatskin Lightmitts
            id: '3572'
            icon: '44068'
            ilvl: '23'
            level: '23'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '31'
            name: Shale Brown
            color: '9601388'
        - item:
            name: Allagan Bronze Piece
            id: '5824'
            icon: '26001'
            ilvl: '15'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 2
    partQuestNo: 32
  - name: Sylphish Concerns
    level: 23
    rowId: 66274
    questId: GaiUsa306_00738
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: South Shroud
        coords: (18.6, 18.8)
        name: Investigate the specified areas.
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Report to Buscarron.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '23'
        avg: 7680
      optional:
        - item:
            name: Goatskin Breeches
            id: '3347'
            icon: '45304'
            ilvl: '23'
            level: '23'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
          stain:
            id: '5'
            name: Charcoal Grey
            color: '4736834'
        - item:
            name: Cotton Kecks
            id: '3345'
            icon: '45099'
            ilvl: '23'
            level: '23'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
        - item:
            name: Cotton Gaskins
            id: '3343'
            icon: '45283'
            ilvl: '22'
            level: '22'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
          stain:
            id: '75'
            name: Shadow Blue
            color: '3618631'
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 33
  - name: Nouveau Riche
    level: 23
    rowId: 69398
    questId: XxaUsa308_03862
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: South Shroud
        coords: (18.4, 21.2)
        name: Speak with Laurentius.
      - location: South Shroud
        coords: (19.8, 20.7)
        name: Speak with Laurentius again.
      - location: South Shroud
        coords: (20.1, 20.9)
        name: Speak with Laurentius yet again.
      - location: South Shroud
        coords: (21.9, 21.4)
        name: Speak with Laurentius...*again*.
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Report to Buscarron.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 27
      timeLimit: 30
      id: '13'
    rewards:
      xp:
        factor: 400
        paramGrowId: '23'
        avg: 7680
      gil: 238
    partQuestNo: 34
  - name: Into the Beast's Maw
    level: 24
    rowId: 66050
    questId: ManFst306_00514
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: South Shroud
        coords: (19.7, 18.1)
        name: Speak with Bloisirant.
      - location: The Thousand Maws of Toto-Rak
        coords: (15.7, 8.3)
        name: "Enter the Thousand Maws of Toto\u2013Rak."
      - location: South Shroud
        coords: (19.7, 18.1)
        name: "Enter the Thousand Maws of Toto\u2013Rak."
      - location: South Shroud
        coords: (18.1, 19.8)
        name: Report to Buscarron.
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - name: "the Thousand Maws of Toto\u2013Rak"
        type: dungeon
        levelRequired: 24
        levelSync: 27
        ilevelRequired: 0
        ilevelSync: 0
    rewards:
      xp:
        factor: 400
        paramGrowId: '24'
        avg: 7920
      gil: 3032
      optional:
        - item:
            name: Iron Scale Mail
            id: '3057'
            icon: '43063'
            ilvl: '23'
            level: '23'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '5'
            name: Charcoal Grey
            color: '4736834'
        - item:
            name: Cotton Trapper's Tunic
            id: '3060'
            icon: '42091'
            ilvl: '23'
            level: '23'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '49'
            name: Marsh Green
            color: '3290657'
        - item:
            name: Cotton Robe
            id: '3062'
            icon: '42053'
            ilvl: '24'
            level: '24'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '11'
            name: Rust Red
            color: '6431239'
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 35
  - name: A Simple Gift
    level: 24
    rowId: 66279
    questId: GaiUsa401_00743
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: South Shroud
      coords: (18.1, 19.8)
      name: Buscarron
    steps:
      - location: East Shroud
        coords: (21.9, 25.9)
        name: Deliver the Azeyma rose oil to Knolexia at Little Solace.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '24'
        avg: 7920
      gil: 1201
      optional:
        - item:
            name: Iron Scale Greaves
            id: '3804'
            icon: '46869'
            ilvl: '23'
            level: '23'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '5'
            name: Charcoal Grey
            color: '4736834'
        - item:
            name: Iron-plated Jackboots
            id: '3802'
            icon: '46833'
            ilvl: '23'
            level: '23'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '32'
            name: Mole Brown
            color: '6378053'
        - item:
            name: Goatskin Duckbills
            id: '3806'
            icon: '46117'
            ilvl: '24'
            level: '24'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
        - item:
            name: Allagan Silver Piece
            id: '5825'
            icon: '26001'
            ilvl: '25'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 36
  - name: Believe in Your Sylph
    level: 24
    rowId: 66280
    questId: GaiUsa402_00744
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: East Shroud
      coords: (22.0, 25.7)
      name: Komuxio
    steps:
      - location: East Shroud
        coords: (25.3, 25.2)
        name: Stand /lookout east of Little Solace.
      - location: New Gridania
        coords: (9.7, 11.1)
        name: Deliver Frixio's missive to Vorsaile Heuloix.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '24'
        avg: 7920
      gil: 1201
    partQuestNo: 37
  - name: Back from the Wood
    level: 24
    rowId: 66282
    questId: GaiUsa404_00746
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (9.7, 11.1)
      name: Vorsaile Heuloix
    steps:
      - location: Western Thanalan
        coords: (11.6, 13.8)
        name: Speak with Tataru.
      - location: The Waking Sands
        coords: (6.3, 6.0)
        name: Enter the Waking Sands.
      - location: The Waking Sands
        coords: (6.9, 6.1)
        name: Speak with Minfilia.
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - id: 783
        name: Back from the Wood
        type: achievement
    rewards:
      xp:
        factor: 400
        paramGrowId: '24'
        avg: 7920
      gil: 1201
      items:
        - item:
            name: Vesper Bay Aetheryte Ticket
            id: '30362'
            icon: '25918'
            ilvl: '1'
            level: '1'
            category:
              id: '63'
              name: Other
              icon: '60159'
          count: 33
    partQuestNo: 38
---