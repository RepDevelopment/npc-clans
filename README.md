# npc-clans

<img src="media/clip.webp" width="100%">

npcs that live in clans, each one has a job like cutting wood. when u come close they come to talk with u and u can trade with them.

they dont follow a fixed script. every npc has goals and a list of actions, each action needs some facts to be true, changes others and has a cost. the planner (GOAP) searches with A* the cheapest chain of actions that gets to the goal, so the npc decides the steps by himself.

### planner search loop

```lua
local open: { Node } = { { facts = start, g = 0, f = missing(start, goal) } }
local closed: { [string]: number } = {}
local expanded = 0
while #open > 0 and expanded < MAX_NODES do
	local bestI = 1
	for i = 2, #open do
		if open[i].f < open[bestI].f then
			bestI = i
		end
	end
	local node = table.remove(open, bestI) :: Node
	if holds(node.facts, goal) then
		local steps: { Action } = {}
		local cur: Node? = node
		while cur and cur.action do
			table.insert(steps, 1, cur.action)
			cur = cur.parent
		end
		return steps
	end
	local key = keyOf(node.facts, keys)
	local best = closed[key]
	if best and best <= node.g then
		continue
	end
	closed[key] = node.g
	expanded += 1
	for _, action in usable do
		if not holds(node.facts, action.pre) or holds(node.facts, action.post) then
			continue
		end
		local facts = table.clone(node.facts)
		for k, v in action.post do
			facts[k] = v
		end
		local g = node.g + costs[action]
		table.insert(open, { facts = facts, g = g, f = g + missing(facts, goal), parent = node, action = action })
	end
end
return nil
```

the full source is private, here are only some parts so u can see how i write it. all rights reserved.
