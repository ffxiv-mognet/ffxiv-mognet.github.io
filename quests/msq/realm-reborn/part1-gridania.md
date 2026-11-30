---
layout: quest-table
expansion: A Realm Reborn
partNo: 1
partChapterNo: 1
title: A Realm Reborn - Part 1 - Gridania
permalink: /quests/msq/realm-reborn/part1/gridania
links:
  next: /quests/msq/realm-reborn/part2
quests:
  - name: Close to Home
    level: 1
    rowId: 65621
    questId: ManFst002_00085
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (11.7, 13.5)
      name: Mother Miounne
    steps:
      - location: New Gridania
        coords: (11.9, 11.8)
        name: Attune yourself to the aetheryte found inside the city.
      - location: Old Gridania
        coords: (14.1, 5.8)
        name: Visit the Lancers' Guild.
      - location: Old Gridania
        coords: (14.7, 9.4)
        name: Listen to Parsemontret's explanation of the markets.
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Report to Miounne at the Carline Canopy.
    expansion:
      id: '0'
      name: A Realm Reborn
    requires:
      - name: Coming to Gridania
        level: 1
        rowId: 65575
        questId: ManFst001_00039
        genre: Gridanian Sidequests
        icon: '71020'
    rewards:
      xp:
        factor: 400
        paramGrowId: '1'
        avg: 400
      gil: 107
    partQuestNo: 1
  - name: To the Bannock
    level: 4
    rowId: 65564
    questId: SubFst005_00028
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
        coords: (23.4, 19.9)
        name: Speak with Galfrid at the Bannock.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '4'
        avg: 1040
      gil: 127
      optional:
        - item:
            name: Altered Thighboots
            id: '27634'
            icon: '49077'
            ilvl: '5'
            level: '5'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '33'
            name: Loam Brown
            color: '4141865'
        - item:
            name: Altered Leather Thighboots
            id: '27665'
            icon: '46102'
            ilvl: '5'
            level: '5'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '33'
            name: Loam Brown
            color: '4141865'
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
          count: 1
    partQuestNo: 2

  - name: A Good Adventurer Is Hard to Find
    level: 1
    rowId: 65537
    questId: SubFst010_00001
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71020'
    issuer:
      location: New Gridania
      coords: (12.2, 12.2)
      name: Bernadette
    steps:
      - location: New Gridania
        coords: (15.2, 12.3)
        name: Speak with Chansteloup.
    nonsequential: true
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 50
        paramGrowId: '1'
        avg: 50
      items:
        - item:
            name: Potion
            id: '4551'
            icon: '20601'
            ilvl: '10'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 2
  - name: Population Control
    level: 1
    nonsequential: true
    rowId: 65573
    questId: SubFst011_00037
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71020'
    issuer:
      location: New Gridania
      coords: (15.2, 12.3)
      name: Chansteloup
    steps:
      - location: Central Shroud
        coords: (24.2, 18.0)
        name: Slay forest funguars.
      - location: New Gridania
        coords: (15.2, 12.3)
        name: Report to Chansteloup.
    expansion:
      id: '0'
      name: A Realm Reborn
    requires:
      - name: A Good Adventurer Is Hard to Find
        level: 1
        rowId: 65537
        questId: SubFst010_00001
        genre: Gridanian Sidequests
        icon: '71020'
    rewards:
      xp:
        factor: 100
        paramGrowId: '1'
        avg: 100
      optional:
        - item:
            name: Leather Eyepatch
            id: '2653'
            icon: '40914'
            ilvl: '5'
            level: '5'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
          stain:
            id: '74'
            name: Midnight Blue
            color: '1579319'
        - item:
            name: Hempen Hat
            id: '2655'
            icon: '41015'
            ilvl: '5'
            level: '5'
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
            name: Allagan Tin Piece
            id: '5823'
            icon: '26001'
            ilvl: '5'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 4
  - name: Essential Oil
    nonsequential: true
    level: 1
    rowId: 65567
    questId: SubFst007_00031
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71020'
    issuer:
      location: Old Gridania
      coords: (6.3, 11.0)
      name: Braya
    steps:
      - location: Central Shroud
        coords: (22.9, 17.0)
        name: Obtain scarlet oil from little ladybugs.
      - location: Old Gridania
        coords: (6.3, 11.0)
        name: Deliver the scarlet oil to Braya.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 100
        paramGrowId: '1'
        avg: 100
      optional:
        - item:
            name: Fingerless Leather Gloves
            id: '3530'
            icon: '44060'
            ilvl: '5'
            level: '5'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '74'
            name: Midnight Blue
            color: '1579319'
        - item:
            name: Leather Lightmitts
            id: '3531'
            icon: '44065'
            ilvl: '5'
            level: '5'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '33'
            name: Loam Brown
            color: '4141865'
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
          count: 1
  - name: A Hard Nut to Crack
    nonsequential: true
    level: 3
    rowId: 65568
    questId: SubFst008_00032
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71020'
    issuer:
      location: New Gridania
      coords: (12.0, 13.4)
      name: Tatasosa
    steps:
      - location: Old Gridania
        coords: (7.3, 9.2)
        name: Speak with Barnabontant.
      - location: North Shroud
        coords: (28.4, 28.3)
        name: Deliver the iron snaffle to Bodwine.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 100
        paramGrowId: '3'
        avg: 240
      optional:
        - item:
            name: Hempen Tabard
            id: '2999'
            icon: '43042'
            ilvl: '5'
            level: '5'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '74'
            name: Midnight Blue
            color: '1579319'
        - item:
            name: Hempen Halfrobe
            id: '3010'
            icon: '42150'
            ilvl: '5'
            level: '5'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
          stain:
            id: '32'
            name: Mole Brown
            color: '6378053'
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
          count: 1
  - name: Derision of Labor
    nonsequential: true
    level: 4
    rowId: 65570
    questId: SubFst009_00034
    genre:
      id: '113'
      name: Gridanian Sidequests
    icon: '71020'
    issuer:
      location: New Gridania
      coords: (12.0, 13.5)
      name: Celestine
    steps:
      - location: Central Shroud
        coords: (23.6, 19.9)
        name: Deliver the provisions to Tsubh Khamazom.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 100
        paramGrowId: '4'
        avg: 260
      gil: 127
      optional:
        - item:
            name: Hempen Sarouel
            id: '3311'
            icon: '45064'
            ilvl: '5'
            level: '5'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
          stain:
            id: '33'
            name: Loam Brown
            color: '4141865'
        - item:
            name: Hempen Tights
            id: '3312'
            icon: '45079'
            ilvl: '5'
            level: '5'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
          stain:
            id: '33'
            name: Loam Brown
            color: '4141865'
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
          count: 3


  - name: Passing Muster
    level: 4
    rowId: 65737
    questId: SubFst045_00201
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (23.4, 19.9)
      name: Galfrid
    steps:
      - location: Central Shroud
        coords: (23.4, 19.9)
        name: Present yourself to Galfrid for inspection.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '4'
        avg: 1040
      gil: 128
      optional:
        - item:
            name: Bone Harpoon
            id: '1820'
            icon: '31810'
            ilvl: '5'
            level: '5'
            category:
              id: '5'
              name: Lancer's Arm
              icon: '60104'
          count: 1
        - item:
            name: Maple Shortbow
            id: '1891'
            icon: '32201'
            ilvl: '5'
            level: '5'
            category:
              id: '4'
              name: Archer's Arm
              icon: '60105'
          count: 1
        - item:
            name: Maple Wand
            id: '1958'
            icon: '32401'
            ilvl: '5'
            level: '5'
            category:
              id: '8'
              name: "One\u2013handed Conjurer's Arm"
              icon: '60107'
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
          count: 1
    partQuestNo: 3
  - name: Chasing Shadows
    level: 5
    rowId: 65981
    questId: ManFst005_00445
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (23.4, 19.9)
      name: Galfrid
    steps:
      - location: Central Shroud
        coords: (27.9, 15.3)
        name: Investigate Lifemend Stump.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 9
      timeLimit: 30
      id: '11'
    rewards:
      xp:
        factor: 400
        paramGrowId: '5'
        avg: 1400
      gil: 132
    partQuestNo: 4
  - name: Eggs over Queasy
    level: 4
    rowId: 69390
    questId: XxaFst034_03854
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (23.4, 19.9)
      name: Galfrid
    steps:
      - location: Central Shroud
        coords: (25.3, 20.3)
        name: Obtain chigoe egg sacs from chigoes.
      - location: Central Shroud
        coords: (25.5, 19.3)
        name: Deliver the chigoe egg sacs to Monranguin at Gilbert's Spire.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '4'
        avg: 1040
      gil: 151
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
          count: 1
    partQuestNo: 5
  - name: Surveying the Damage
    level: 4
    rowId: 65711
    questId: SubFst038_00175
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (25.5, 19.3)
      name: Monranguin
    steps:
      - location: Central Shroud
        coords: (24.7, 24.0)
        name: Recover the survey records.
      - location: Central Shroud
        coords: (24.7, 24.0)
        name: Recover the boxes of surveyor's instruments.
      - location: Central Shroud
        coords: (24.7, 24.0)
        name: Recover the surveyor's rope.
      - location: Central Shroud
        coords: (27.2, 20.8)
        name: Return the surveying equipment to Pauline at Gabineaux's Bower.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '4'
        avg: 1040
      gil: 179
      optional:
        - item:
            name: Hempen Acton
            id: '3008'
            icon: '43012'
            ilvl: '8'
            level: '8'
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
            name: Hempen Cowl
            id: '3000'
            icon: '43601'
            ilvl: '8'
            level: '8'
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
            name: Allagan Bronze Piece
            id: '5824'
            icon: '26001'
            ilvl: '15'
            level: '1'
            category:
              id: '61'
              name: Miscellany
              icon: '60153'
          count: 1
    partQuestNo: 6
  - name: A Soldier's Breakfast
    level: 4
    rowId: 69391
    questId: XxaFst031_03855
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (27.2, 20.8)
      name: Pauline
    steps:
      - location: Central Shroud
        coords: (31.1, 20.4)
        name: Obtain an anole egg.
      - location: Central Shroud
        coords: (31.1, 20.4)
        name: Slay three anoles.
      - location: Central Shroud
        coords: (27.2, 20.8)
        name: Report to Pauline at Gabineaux's Bower.
      - location: Central Shroud
        coords: (23.6, 19.9)
        name: Deliver the egg to Tsubh Khamazom at the Bannock.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '4'
        avg: 1040
      gil: 186
      optional:
        - item:
            name: Bronze Spear
            id: '1821'
            icon: '31806'
            ilvl: '8'
            level: '8'
            category:
              id: '5'
              name: Lancer's Arm
              icon: '60104'
          count: 1
        - item:
            name: Maple Longbow
            id: '1892'
            icon: '32205'
            ilvl: '8'
            level: '8'
            category:
              id: '4'
              name: Archer's Arm
              icon: '60105'
          count: 1
        - item:
            name: Whispering Maple Wand
            id: '1959'
            icon: '32401'
            ilvl: '8'
            level: '8'
            category:
              id: '8'
              name: "One\u2013handed Conjurer's Arm"
              icon: '60107'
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
    partQuestNo: 7
  - name: Spirithold Broken
    level: 9
    rowId: 65665
    questId: SubFst035_00129
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (23.4, 19.9)
      name: Galfrid
    steps:
      - location: Central Shroud
        coords: (27.4, 23.8)
        name: Speak with Alestan.
      - location: Central Shroud
        coords: (27.7, 24.7)
        name: Rescue the missing conjurers and Wood Wailers.
      - location: Central Shroud
        coords: (26.7, 25.3)
        name: Rescue the Hearer.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 13
      timeLimit: 30
      id: '15'
    rewards:
      xp:
        factor: 400
        paramGrowId: '9'
        avg: 3240
      gil: 206
    partQuestNo: 8
  - name: On to Bentbranch
    level: 10
    rowId: 65712
    questId: SubFst027_00176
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
        coords: (20.3, 22.0)
        name: Speak with Keitha at Bentbranch Meadows.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      optional:
        - item:
            name: Hempen Trousers
            id: '3318'
            icon: '45015'
            ilvl: '10'
            level: '10'
            category:
              id: '36'
              name: Legs
              icon: '60128'
          count: 1
          stain:
            id: '11'
            name: Rust Red
            color: '6431239'
        - item:
            name: Amateur's Breeches
            id: '3316'
            icon: '45035'
            ilvl: '10'
            level: '10'
            category:
              id: '36'
              name: Legs
              icon: '60128'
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
    partQuestNo: 9
  - name: You Shall Not Trespass
    level: 10
    rowId: 65912
    questId: SubFst049_00376
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (20.3, 22.0)
      name: Keitha
    steps:
      - location: Central Shroud
        coords: (18.9, 20.6)
        name: Speak with Roseline.
      - location: Central Shroud
        coords: (17.3, 20.1)
        name: Slay Qiqirn scramblers.
      - location: Central Shroud
        coords: (18.9, 20.6)
        name: Report to Roseline at the Matron's Lethe.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      optional:
        - item:
            name: Leather Jacket
            id: '3016'
            icon: '43026'
            ilvl: '10'
            level: '10'
            category:
              id: '35'
              name: Body
              icon: '60126'
          count: 1
        - item:
            name: Amateur's Dalmatica
            id: '3015'
            icon: '42017'
            ilvl: '10'
            level: '10'
            category:
              id: '35'
              name: Body
              icon: '60126'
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
    partQuestNo: 10
  - name: Don't Look Down
    level: 10
    rowId: 65913
    questId: SubFst056_00377
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (18.9, 20.6)
      name: Osha Jaab
    steps:
      - location: Central Shroud
        coords: (17.7, 19.5)
        name: Remove blue trumpets.
      - location: Central Shroud
        coords: (17.6, 19.1)
        name: Report to Theodore at the Matron's Lethe.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      gil: 191
      optional:
        - item:
            name: Bronze Sallet
            id: '2662'
            icon: '40020'
            ilvl: '10'
            level: '10'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
          stain:
            id: '11'
            name: Rust Red
            color: '6431239'
        - item:
            name: Amateur's Hempen Coif
            id: '2661'
            icon: '41527'
            ilvl: '10'
            level: '10'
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
    partQuestNo: 11
  - name: In the Grim Darkness of the Forest
    level: 10
    rowId: 65915
    questId: SubFst058_00379
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (17.6, 19.1)
      name: Theodore
    steps:
      - location: Central Shroud
        coords: (18.9, 20.6)
        name: Speak with Roseline.
      - location: Central Shroud
        coords: (19.5, 18.5)
        name: Search for signs of the shadowy figure.
      - location: Central Shroud
        coords: (18.9, 20.6)
        name: Deliver the leather bag to Roseline.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      optional:
        - item:
            name: Leather Jackboots
            id: '3770'
            icon: '46816'
            ilvl: '10'
            level: '10'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '11'
            name: Rust Red
            color: '6431239'
        - item:
            name: Amateur's Duckbills
            id: '3769'
            icon: '46109'
            ilvl: '10'
            level: '10'
            category:
              id: '38'
              name: Feet
              icon: '60130'
          count: 1
          stain:
            id: '29'
            name: Chestnut Brown
            color: '4008205'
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
    partQuestNo: 12
  - name: Threat Level Elevated
    level: 10
    rowId: 65916
    questId: SubFst059_00380
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (18.9, 20.6)
      name: Roseline
    steps:
      - location: Central Shroud
        coords: (23.2, 19.0)
        name: Show Roseline's message to Elmar.
      - location: Central Shroud
        coords: (23.2, 22.8)
        name: Show Roseline's message to Bernard.
      - location: Central Shroud
        coords: (20.1, 21.7)
        name: Show Roseline's message to Eylgar.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      gil: 191
    partQuestNo: 13
  - name: Migrant Marauders
    level: 10
    rowId: 65917
    questId: SubFst060_00381
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (20.1, 21.7)
      name: Eylgar
    steps:
      - location: Central Shroud
        coords: (23.3, 25.4)
        name: Search for signs of the winged beasts.
      - location: Central Shroud
        coords: (22.4, 26.0)
        name: Speak with Lothaire.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      gil: 189
      optional:
        - item:
            name: Hempen Bracers
            id: '3539'
            icon: '44042'
            ilvl: '11'
            level: '11'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '41'
            name: Halatali Yellow
            color: '10847280'
        - item:
            name: Hempen Dress Gloves
            id: '3538'
            icon: '44159'
            ilvl: '11'
            level: '11'
            category:
              id: '37'
              name: Hands
              icon: '60129'
          count: 1
          stain:
            id: '25'
            name: Aldgoat Brown
            color: '10651484'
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
    partQuestNo: 14
  - name: A Hearer Is Often Late
    level: 10
    rowId: 65920
    questId: SubFst068_00384
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (22.4, 26.0)
      name: Lothaire
    steps:
      - location: Central Shroud
        coords: (20.1, 31.0)
        name: Speak with Leonnie.
      - location: Central Shroud
        coords: (25.0, 28.1)
        name: Speak with Armelle at the Mirror Planks.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      gil: 200
      optional:
        - item:
            name: Feathered Harpoon
            id: '1823'
            icon: '31811'
            ilvl: '12'
            level: '12'
            category:
              id: '5'
              name: Lancer's Arm
              icon: '60104'
          count: 1
        - item:
            name: Wrapped Maple Longbow
            id: '1894'
            icon: '32207'
            ilvl: '13'
            level: '13'
            category:
              id: '4'
              name: Archer's Arm
              icon: '60105'
          count: 1
        - item:
            name: Budding Maple Wand
            id: '1960'
            icon: '32403'
            ilvl: '11'
            level: '11'
            category:
              id: '8'
              name: "One\u2013handed Conjurer's Arm"
              icon: '60107'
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
          count: 1
    partQuestNo: 15
  - name: Salvaging the Scene
    level: 10
    rowId: 65923
    questId: SubFst073_00387
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (25.0, 28.1)
      name: Armelle
    steps:
      - location: Central Shroud
        coords: (24.5, 31.4)
        name: Salvage the cargo.
      - location: Central Shroud
        coords: (20.3, 22.0)
        name: Deliver the cargo to Keitha at Bentbranch Meadows.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '10'
        avg: 3420
      gil: 160
    partQuestNo: 16
  - name: Leia's Legacy
    level: 14
    rowId: 65697
    questId: SubFst055_00161
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (20.2, 21.6)
      name: Luquelot
    steps:
      - location: Central Shroud
        coords: (22.0, 21.7)
        name: Question the people of Bentbranch Meadows.
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Speak with Luquelot.
      - location: Central Shroud
        coords: (17.7, 27.4)
        name: Subdue the thief, and take back Leia's egg.
      - location: Central Shroud
        coords: (17.7, 27.4)
        name: Retrieve Leia's egg.
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Return Leia's egg to Luquelot.
      - location: Central Shroud
        coords: (20.2, 21.6)
        name: Speak with Luquelot.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 18
      timeLimit: 30
      id: '14'
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 101
      items:
        - item:
            name: Antidote
            id: '4564'
            icon: '20641'
            ilvl: '10'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 5
      optional:
        - item:
            name: Leather Targe
            id: '2229'
            icon: '30007'
            ilvl: '12'
            level: '12'
            category:
              id: '11'
              name: Shield
              icon: '60110'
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
    partQuestNo: 17
  - name: Dread Is in the Air
    level: 14
    rowId: 65982
    questId: ManFst006_00446
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Central Shroud
      coords: (20.2, 21.6)
      name: Luquelot
    steps:
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Deliver Luquelot's letter to Miounne.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 230
    partQuestNo: 18
  - name: To Guard a Guardian
    level: 14
    rowId: 65983
    questId: ManFst007_00447
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (11.7, 13.5)
      name: Mother Miounne
    steps:
      - location: Seat of the First Bow
        coords: (3.5, 3.4)
        name: Deliver Miounne's letter to Bowlord Lewin.
      - location: Central Shroud
        coords: (15.4, 24.8)
        name: Make haste to the Guardian Tree.
      - location: Central Shroud
        coords: (15.4, 24.8)
        name: Return to the Seat of the First Bow and speak with Lewin.
      - location: Seat of the First Bow
        coords: (3.5, 3.4)
        name: Speak with Lewin.
    expansion:
      id: '0'
      name: A Realm Reborn
    soloDuty:
      levelSync: 18
      timeLimit: 30
      id: '12'
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      items:
        - item:
            name: Gridanian Ring
            id: '4428'
            icon: '54410'
            ilvl: '15'
            level: '15'
            category:
              id: '43'
              name: Ring
              icon: '60135'
          count: 1
    partQuestNo: 19
  - name: Festive Endeavors
    level: 14
    rowId: 65984
    questId: ManFst008_00448
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Seat of the First Bow
      coords: (3.5, 3.4)
      name: Lewin
    steps:
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Consult Miounne.
      - location: New Gridania
        coords: (10.3, 12.3)
        name: Collect the artifact from Beatin.
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Deliver the wooden lockbox to Miounne.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 230
      items:
        - item:
            name: Monoa Mask
            id: '2651'
            icon: '40403'
            ilvl: '1'
            level: '1'
            category:
              id: '34'
              name: Head
              icon: '60124'
          count: 1
    partQuestNo: 20
  - name: Renewing the Covenant
    level: 14
    rowId: 65985
    questId: ManFst009_00449
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: New Gridania
      coords: (11.7, 13.5)
      name: Mother Miounne
    steps:
      - location: Old Gridania
        coords: (10.1, 8.8)
        name: Put on the Monoa mask and speak with Estaine.
      - location: Lotus Stand
        coords: (6.2, 6.1)
        name: Speak with Kan-E-Senna at the Lotus Stand.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 319
    partQuestNo: 21
  - name: The Gridanian Envoy
    level: 14
    rowId: 66043
    questId: ManFst200_00507
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Lotus Stand
      coords: (6.2, 6.1)
      name: Kan-E-Senna
    steps:
      - location: New Gridania
        coords: (11.7, 13.5)
        name: Speak with Miounne.
      - location: New Gridania
        coords: (11.8, 13.3)
        name: Speak with Lionnellais at the airship landing.
      - location: New Gridania
        coords: (11.3, 13.7)
        name: Board the airship.
      - location: Limsa Lominsa Upper Decks
        coords: (11.1, 10.9)
        name: Speak with the storm honor guard.
      - location: Limsa Lominsa Lower Decks
        coords: (11.4, 10.9)
        name: "Present Kan\u2013E\u2013Senna's missive to Zanthael at Bulwark Hall."
      - location: Limsa Lominsa Upper Decks
        coords: (10.7, 11.1)
        name: Speak with L'nophlo at the airship landing.
      - location: Limsa Lominsa Upper Decks
        coords: (11.0, 11.5)
        name: Board the airship.
      - location: Ul'dah - Steps of Nald
        coords: (10.9, 11.3)
        name: Speak with the flame honor guard.
      - location: Ul'dah - Steps of Thal
        coords: (10.7, 12.9)
        name: "Present Kan\u2013E\u2013Senna's missive to Bartholomew on the Hustings\
          \ Strip."
    expansion:
      id: '0'
      name: A Realm Reborn
    unlocks:
      - id: 311
        name: Gone from Gridania
        type: achievement
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 286
      items:
        - item:
            name: Wind-up Airship
            id: '6213'
            icon: '59445'
            ilvl: '1'
            level: '1'
            category:
              id: '81'
              name: Minion
              icon: '60155'
          count: 1
    partQuestNo: 22
  - name: Call of the Sea
    level: 14
    rowId: 66210
    questId: SubWil141_00674
    genre:
      id: '1'
      name: Seventh Umbral Era
    icon: '71000'
    issuer:
      location: Ul'dah - Steps of Thal
      coords: (10.7, 12.9)
      name: Bartholomew
    steps:
      - location: Limsa Lominsa Upper Decks
        coords: (11.6, 11.1)
        name: Speak with Baderon at the Drowning Wench in Limsa Lominsa.
    expansion:
      id: '0'
      name: A Realm Reborn
    rewards:
      xp:
        factor: 400
        paramGrowId: '14'
        avg: 5520
      gil: 286
      items:
        - item:
            name: Phoenix Down
            id: '4570'
            icon: '20650'
            ilvl: '50'
            level: '1'
            category:
              id: '44'
              name: Medicine
              icon: '60136'
          count: 3
      optional:
        - item:
            name: Bronze Cuirass
            id: '3026'
            icon: '48001'
            ilvl: '15'
            level: '15'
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
            name: Cotton Shirt
            id: '3022'
            icon: '42105'
            ilvl: '14'
            level: '14'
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
            name: Cotton Cowl
            id: '3024'
            icon: '43610'
            ilvl: '15'
            level: '15'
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
    partQuestNo: 23



---