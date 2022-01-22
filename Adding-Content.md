## Gatherable Resources
A gatherable resource are resources that continue to respawn. Uncollisionable.

Add a new entry in "..data/places.json":

 
`
{
  ​"name"​: ​"​rocks​"​,
  "type"​: ​"​Gathering​"​,
  ​"description"​: ​"​Just some rocks on the floor​"​,
  "collisionType"​: ​"​None​"​,
  "additionalProperties"​: {
    "spawnRate"​: ​0.1​,
    "max"​: ​100
   }
}`

Add an image of the same name in "Content/Places/{name}.png"

spawnRate (float): How often the resource spawns. The smaller the number, the slower the spawn

max (int): The maximum of this resource on the map