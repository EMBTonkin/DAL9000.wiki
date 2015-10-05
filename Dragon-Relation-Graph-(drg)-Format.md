
`<?xml version='1.0' encoding='UTF-8'?> `

`<drg xmlns='http://www.FR.awesomethread.com'> //change to DRG thread once we make it`

`  <Family>`

`  <title>Master Demo Group</title> `

`  <Dragon>`
`    <id>an ID number</id>`
`    <name>Name in string form with consistant capitalization</name>`
`    <parents>Space seperated ID numbers</parents> `
`    <children>Space seperated ID numbers</children>`
`    `
`    <exalted>Boolian where false means not exaulted</exalted>`
`    <matingType>Boolian where false means not male</matingType>`
`    `
`    <species>String of the exact species name, with capitals (EG: 'Spiral')</species> `
`    <primary>A color name followed by a space followed by a gene name, both capitalized (EG: 'Caribbean Iridescent')</primary>`
`    <secondary>Same as Above</secondary>`
`    <tertiary>Same as Above</tertiary>`
`    `
`     //do Macs, PCs, and Linux use the same filepath format? I think they do.  I hope they do.  I'll find out in the morning.`
`    <comment>Your text here.  Whatever you like.  Probably a string.  Rar!</comment>`
`    `
`    <DragonTree>// I stand by that it would be useful to have tags for program specific info`
`      Tags for information specific to each dragon your program needs.  Not a place for general non-dragon specific information that your program needs.`
`      Example:`
`      <MainMate>Id or name or something</MainMate>`
`      <image>Filepath to the image</image>`
`    </DragonTree>// Really it should say <INSERT PROGRAM NAME HERE>, but that's verbose for this example.  In the real specification maybe.`
`    `
`    <DAL9000> // here is some stuff my program would have.`
`      <image>Filepath to the image</image>`
`      <gen>number saying what level of the grid the dragon is on</gen>// I could calculate this on the fly every time, I suppose.`
`      `
`      <anestors2>Space seperated ID numbers</anestors2>`
`      <anestors3>Space seperated ID numbers</anestors3>`
`      <anestors4>Space seperated ID numbers</anestors4>`
`      <anestors5>Space seperated ID numbers</anestors5>`
`      `
`      <decendants2>Space seperated ID numbers</decendants2>`
`      <decendants3>Space seperated ID numbers</decendants3>`
`      <decendants4>Space seperated ID numbers</decendants4>`
`      <decendants5>Space seperated ID numbers</decendants5>`
`      `
`      <xPos>number</xPos>// for if you want to permantently move the dragon around.  I could go without this, but I think my program would be cooler if you had it.`
`      <yPos>number</yPos>`
`    </DAL9000>`
`  </Dragon>`
`  `
`  <Dragon>`
`    More dragon.  As many dragon as you like.  EVEN FIVE WHOLE DRAGON.`
`  </Dragon>`
`  `
`  </Family>`
`</drg>`