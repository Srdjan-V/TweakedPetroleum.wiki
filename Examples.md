# Importing 

`import mods.TweakedPetroleum.TweakedReservoir;`

Use this to import TweakedReservoir

# registerPowerUsage

`TweakedReservoir.registerPowerUsage(0, 16000, 1024);`

A power tier 0, with a capacity of `16.000` and a consumption of `1.024 RF/t`


`TweakedReservoir.registerPowerUsage(1, 160000, 10240);`

A power tier 1, with a capacity of `160.000` and a consumption of `10.240 RF/t`

# registerReservoir

`TweakedReservoir.registerReservoir("Desert Oil Reservoir", <liquid:oil>, 15000000, 30000000, 25 , 50, 5, 0,
	[], [0], [], ["SANDY","HOT"]);`

This reservoir will consume `1.024 RF/t` and will pump fluid at a rate of `50 mb/t` until drained, after witch it will produce `25 mb/t` consistently. 
 
`TweakedReservoir.registerReservoir("Deep Ocean Oil Reservoir", <liquid:oil>, 15000000, 30000000, 100 , 500, 5, 1,
	[], [0], [], ["OCEAN","WET"]);`
This reservoir will consume `10.240 RF/t` and will pump fluid at a rate of `500mb/t` until drained, after witch it will produce `100 mb/t` consistently.


# Default reservoirs from IP


'TweakedReservoir.registerReservoir("aquifer", <liquid:water>, 5000000, 10000000, 6, 25, 30, 0,
	[], [0], [], []);'

'TweakedReservoir.registerReservoir("oil", <liquid:oil>, 2500000, 15000000, 6, 25, 40, 0,
	[1], [], [], []);'

'TweakedReservoir.registerReservoir("lava", <liquid:lava>, 250000, 1000000, 0, 25, 30, 0,
	[1], [], [], []);'

 