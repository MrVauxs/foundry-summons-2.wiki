# Summon Menu Examples

```js
foundrySummons.SummonMenu.start({
	updateData: { name: "Test Summon", prototypeToken: { name: "Test Summon" } },
	packs: ["pf2e.pathfinder-npc-core"],
	toggles: [
		{
			id: "test1",
			name: "Has \"A\"",
			description: "Desc",
			func: (_actor, _input) => _input ? _actor.name.toLocaleLowerCase().includes("a") : true,
			indexedFields: ["system.details.level.value"],
		},
		{
			id: "test2",
			name: "Has \"B\"",
			description: "Desc 2",
			func: (_actor, _input) => _input ? _actor.name.toLocaleLowerCase().includes("b") : true,
		},
		{
			id: "test3",
			name: "Has \"C\"",
			description: "Desc 3",
			func: (_actor, _input) => _input ? _actor.name.toLocaleLowerCase().includes("c") : true,
		},
	],
	searches: [
		{
			id: "test4",
			placeholder: "Doesn't Have...",
			description: "Desc",
			func: (_actor, _input) => _input ? !_actor.name.toLocaleLowerCase().includes(_input.toLocaleLowerCase()) : true,
		}
	],
	dropdowns: [
		{
			id: "test5",
			name: "Something",
			description: "Desc",
			options: [
				{ label: "Test 1", value: 1 },
				{ label: "Test 2", value: 2 },
			],
			func: (_actor, _input) => true,
		},
	],
})
```

<img width="882" height="699" alt="image" src="https://github.com/user-attachments/assets/8bd6a43c-163a-45ec-9353-eb5ef568df31" />

# Summon Token Examples

```js
foundrySummons.pick({ 
    uuid: "Compendium Actor UUID", 
    updateData: { 
       ["system.details.level.value"]: 10 
    }
});
```


```js
foundrySummons.pick({ 
    uuid: "Actor UUID", 
    tokenData: { name: "TEST", alpha: 0 },
    drawPing: false,
});
```

> [!note]
> It is worth noting that existing actors (i.e. ones not in a compendium) wont be updated as per `updateData` due to it inherently being a risky operation for what should be temporary actors. The module warns you if you are attempting to pass updates to an actor that won't accept them.