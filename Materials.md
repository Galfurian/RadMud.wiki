# Materials
-----------
## List of Materials
--------------------
There are 10 classes of materials:

 1.  Metal.
 2.  Stone.
 3.  Wood.
 4.  Skin.
 5.  Cloth.
 6.  Vegetable.
 7.  Meat.
 8.  Glass.
 9.  Paper.
 10. Coal.

### 1. Metal
    N.   | Name        | Worth | Hardness | Lightness |
    -----#-------------#-------#----------#-----------#
    1.   | Tin         |    2  |       1  |        1  |
    2.   | Copper      |    2  |      10  |        9  |
    3.   | Malachite   |    2  |       5  |        5  |
    4.   | Iron        |   12  |      25  |        7  |
    5.   | Lead        |    8  |      20  |       11  |
    6.   | Titanium    |   24  |      20  |        4  |
    7.   | Silver      |    6  |       8  |       10  |
    8.   | Gold        |   12  |      13  |       20  |
    9.   | Platinum    |   24  |      15  |       21  |
    10.  | Bronze      |   12  |      20  |        9  |
    11.  | Steel       |   48  |      35  |        8  |

### 2. Stone
    N.   | Name        | Worth | Hardness | Lightness |
    -----#-------------#-------#----------#-----------#
    50.  | Clay        |     1 |        1 |         8 |
    51.  | Marble      |     4 |        5 |        20 |
    52.  | Granite     |     6 |       10 |        22 |
    53.  | Basalt      |    12 |       15 |        24 |
    54.  | Obsidian    |    24 |       20 |        14 |
    55.  | Quartz      |     6 |       10 |        21 |
    56.  | Sapphire    |     8 |       20 |        16 |
    57.  | Ruby        |    12 |       30 |        15 |
    58.  | Emerald     |    24 |       50 |        20 |
    59.  | Diamond     |    64 |       75 |        24 |

### 3. Wood
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    100. | Oak          |     4 |        8 |        10 |
    101. | Pine			|     6 |       10 |        14 |
    102. | Maple		|     8 |       12 |        12 |
    103. | Birch		|    10 |       14 |        16 |
    104. | Ash			|    12 |       16 |        14 |
    105. | Chestnut		|    14 |       18 |        18 |
    106. | Mahogany		|    16 |       20 |        20 |
    107. | Ebony		|    18 |       22 |        24 |

### 4. Skin
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    150. | Fur			|     1 |        1 |         4 |
    151. | Leather		|     2 |        4 |         6 |
    152. | Bearskin		|     4 |        8 |        12 |
    153. | Feather		|     2 |        1 |         1 |
    154. | Skin			|     8 |        6 |         6 |
    155. | Bone			|     4 |       12 |        10 |

### 5. Cloth
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    200. | Wool			|     1 |        1 |         4 |
    201. | Silk			|     2 |        2 |         2 |
    202. | Linen		|     3 |        3 |         2 |
    203. | Cotton		|     4 |        4 |         4 |

### 6. Vegetable
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    250. | Plant		|     1 |        1 |         1 |
    251. | Angelica		|     1 |        1 |         1 |
    252. | Chamomile	|     1 |        1 |         1 |
    253. | Aloe			|     1 |        1 |         1 |
    254. | Bitterweed	|     1 |        1 |         1 |
    255. | Brier		|     1 |        1 |         1 |
    256. | Daisy		|     1 |        1 |         1 |
    257. | Aconitum		|     1 |        1 |         1 |

### 7. Meat
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    300. | Meat			|     5 |        1 |         1 |

### 8. Glass
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    350. | Glass		|    50 |        1 |        10 |

### 9. Paper
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    400. | Paper		|    20 |        1 |         1 |
    450. | Papyrus		|    10 |        1 |         1 |

### 10. Coal
    N.   | Name         | Worth | Hardness | Lightness |
    -----#--------------#-------#----------#-----------#
    500. | Coal			|    30 |        1 |        20 |
    501. | Charcoal		|    15 |        1 |        10 |
    
## DB Table and Insert
-----------
    CREATE TABLE `Material` (
    	`vnum`	INTEGER PRIMARY KEY,
    	`name`	TEXT,
    	`worth`	INTEGER,
    	`hardness`	INTEGER,
    	`lightness`	INTEGER
    );

	INSERT INTO `Material` VALUES
	(1   , 'Tin'         , 1,    2  ,       1  ,        1),
	(2   , 'Copper'      , 1,    2  ,      10  ,        9),
	(3   , 'Malachite'   , 1,    2  ,       5  ,        5),
	(4   , 'Iron'        , 1,   12  ,      25  ,        7),
	(5   , 'Lead'        , 1,    8  ,      20  ,       11),
	(6   , 'Titanium'    , 1,   24  ,      20  ,        4),
	(7   , 'Silver'      , 1,    6  ,       8  ,       10),
	(8   , 'Gold'        , 1,   12  ,      13  ,       20),
	(9   , 'Platinum'    , 1,   24  ,      15  ,       21),
	(10  , 'Bronze'      , 1,   12  ,      20  ,        9),
	(11  , 'Steel'       , 1,   48  ,      35  ,        8);

	INSERT INTO `Material` VALUES
	(50  , 'Clay'        , 2,     1 ,        1 ,         8 ),
	(51  , 'Marble'      , 2,     4 ,        5 ,        20 ),
	(52  , 'Granite'     , 2,     6 ,       10 ,        22 ),
	(53  , 'Basalt'      , 2,    12 ,       15 ,        24 ),
	(54  , 'Obsidian'    , 2,    24 ,       20 ,        14 ),
	(55  , 'Quartz'      , 2,     6 ,       10 ,        21 ),
	(56  , 'Sapphire'    , 2,     8 ,       20 ,        16 ),
	(57  , 'Ruby'        , 2,    12 ,       30 ,        15 ),
	(58  , 'Emerald'     , 2,    24 ,       50 ,        20 ),
	(59  , 'Diamond'     , 2,    64 ,       75 ,        24 );

	INSERT INTO `Material` VALUES
	(100 , 'Oak'         , 3,     4 ,        8 ,        10 ),
	(101 , 'Pine'		 , 3,     6 ,       10 ,        14 ),
	(102 , 'Maple'		 , 3,     8 ,       12 ,        12 ),
	(103 , 'Birch'		 , 3,    10 ,       14 ,        16 ),
	(104 , 'Ash'		 , 3,    12 ,       16 ,        14 ),
	(105 , 'Chestnut'	 , 3,    14 ,       18 ,        18 ),
	(106 , 'Mahogany'	 , 3,    16 ,       20 ,        20 ),
	(107 , 'Ebony'		 , 3,    18 ,       22 ,        24 );

	INSERT INTO `Material` VALUES
	(150 , 'Fur'		 , 4,     1 ,        1 ,         4 ),
	(151 , 'Leather'	 , 4,     2 ,        4 ,         6 ),
	(152 , 'Bearskin'	 , 4,     4 ,        8 ,        12 ),
	(153 , 'Feather'	 , 4,     2 ,        1 ,         1 ),
	(154 , 'Skin'		 , 4,     8 ,        6 ,         6 ),
	(155 , 'Bone'		 , 4,     4 ,       12 ,        10 );

	INSERT INTO `Material` VALUES
	(200 , 'Wool'		 , 5,     1 ,        1 ,         4 ),
	(201 , 'Silk'		 , 5,     2 ,        2 ,         2 ),
	(202 , 'Linen'		 , 5,     3 ,        3 ,         2 ),
	(203 , 'Cotton'		 , 5,     4 ,        4 ,         4 );

	INSERT INTO `Material` VALUES
	(250 , 'Plant'		 , 6,     1 ,        1 ,         1 ),
	(251 , 'Angelica'	 , 6,     1 ,        1 ,         1 ),
	(252 , 'Chamomile'	 , 6,     1 ,        1 ,         1 ),
	(253 , 'Aloe'		 , 6,     1 ,        1 ,         1 ),
	(254 , 'Bitterweed'	 , 6,     1 ,        1 ,         1 ),
	(255 , 'Brier'		 , 6,     1 ,        1 ,         1 ),
	(256 , 'Daisy'		 , 6,     1 ,        1 ,         1 ),
	(257 , 'Aconitum'	 , 6,     1 ,        1 ,         1 );

	INSERT INTO `Material` VALUES
	(300 , 'Meat'		 , 7,     5 ,        1 ,         1 );

	INSERT INTO `Material` VALUES
	(350 , 'Glass'		 , 8,    50 ,        1 ,        10 );

	INSERT INTO `Material` VALUES
	(400 , 'Paper'		 , 9,    20 ,        1 ,         1 ),
	(450 , 'Papyrus'	 , 9,    10 ,        1 ,         1 );

	INSERT INTO `Material` VALUES
	(500 , 'Coal'		 ,10,    30 ,        1 ,        20 ),
	(501 , 'Charcoal'	 ,10,    15 ,        1 ,        10 );

----
Back to [Home](https://bitbucket.org/Shalander/radmud/wiki/Home).
