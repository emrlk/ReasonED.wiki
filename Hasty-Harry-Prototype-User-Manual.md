**Authors:** Nolan Marchione, Emily Louk

# Overview
Harry is an astronaut who visits other planets and reports his findings. However, he tends to make hasty generalizations about what he discovers without proper evidence. Players will visit different planets with Harry. On each planet, players must navigate and collect enough information to help Harry avoid generalizing in his planet report. Information will be gathered from artifacts that are hidden around the terrain. Once enough artifacts are collected, the player returns to the spaceship to help Harry with the report. As Harry makes generalizations, players must spot them and use the artifacts they collected to disprove them.

## Title Screen
The Title Screen offers two options: "Tutorial" and "Play". Both options start the game, as the tutorial was not finished in time.

![Godot_v3 5 3-stable_win64_fhBbyBMdoK](https://github.com/emrlk/ReasonED/assets/114199489/e3a71da1-ae55-4b15-ad5f-81c14a7a70c7)

## Overworld
Upon entering the overworld, players may encounter different artifacts around the environment. Currently, the game loads into a test level, but three levels exist in the code.

![Godot_v3 5 3-stable_win64_X1JslSnede](https://github.com/emrlk/ReasonED/assets/114199489/fb9b257b-d962-4e6e-8037-848f678d2982)

![Godot_v3 5 3-stable_win64_mwN1xRAfBk](https://github.com/emrlk/ReasonED/assets/114199489/237e5748-8555-4240-911b-8e155bd0f9c6)

![Godot_v3 5 3-stable_win64_kpMJXbtAs7](https://github.com/emrlk/ReasonED/assets/114199489/6bbc30aa-5feb-48d3-b1b1-1b3c2fb70c09)

![Godot_v3 5 3-stable_win64_117lPqvcNf](https://github.com/emrlk/ReasonED/assets/114199489/3face8d8-683c-4ebc-893c-161cad379ac1)

## Challenges

Due to time constraints, the logic for challenging Harry was not implemented. The goal for each level is to explore the environment, looking for 6 artifacts. Once the artifacts are collected, the player returns to the starting ship and challenges Harry's claims about the planet. If the player does not have enough artifacts, a message is displayed telling the player how many more artifacts they need to continue.

![Godot_v3 5 3-stable_win64_ziGk2YXmDv](https://github.com/emrlk/ReasonED/assets/114199489/ed93f69d-5964-42b9-826c-6d3fc64cf696)

## Artifacts

**_Planet 1: Earth-like_**

**Large Tooth**

![Tooth](https://github.com/emrlk/ReasonED/assets/114199489/a277a1bd-6cc8-40f3-bd07-fe81f93363d6)

Example Claim: "The animals on this planet must've photosynthesized all of their energy!"

**Fossilized Plant**

![Plant](https://github.com/emrlk/ReasonED/assets/114199489/6a49f007-1d28-419b-8f78-3f3c9c130c87)

Example Claim: "The oxygen on this planet probably came from life in the water."

**Preserved Bug**

![Bug](https://github.com/emrlk/ReasonED/assets/114199489/9166ef39-6ccc-473f-afaa-208da7241d0a)

Example Claim: "All of the animals on the planet had to have been massive!"

**Footprint**

![Footprint](https://github.com/emrlk/ReasonED/assets/114199489/7c4bdf39-40fa-4fb9-9e40-971fe90aea22)

Example Claim: "The animals had to have rolled everywhere, look how flat everything is!"

**Feather**

![Feather](https://github.com/emrlk/ReasonED/assets/114199489/5e965488-a2c8-49c2-ace8-afac9f3c82f8)

Example Claim: "Life here must've been stuck to the ground, I don't see any birds flying around."

**Shell Fragments**

![Shells](https://github.com/emrlk/ReasonED/assets/114199489/2ee0fc6f-7793-4c09-a328-8b5f1c271ac2)

Example Claim: "The wildlife is probably exclusive to dry land, I mean look at how many fossils are around!"

**_Planet 2: Alien Ruins_**

**Statue with Text**

![Statue Part](https://github.com/emrlk/ReasonED/assets/114199489/9f5db252-9c70-4643-8b90-3044e42c6354)

Example Claim: "The aliens that were here probably came here exclusively for resources."

**Datapad**

![Datapad](https://github.com/emrlk/ReasonED/assets/114199489/e2b31770-f5d8-462c-b513-ca7bbcb64b59)

Example Claim: "They must've spread information by ear exclusively."

**Mining Tool**

![Mining Tool](https://github.com/emrlk/ReasonED/assets/114199489/0bba7132-8625-4752-9586-ecd6a2dbfb59)

Example Claim: "They must've had large hands to dig up these rocks!"

**Battery**

![Battery](https://github.com/emrlk/ReasonED/assets/114199489/15acc8cb-3fee-4a47-a05e-c7dbf938d332)

Example Claim: "They're aliens right? I bet that all of their tools are powered by small reactors of some kind."

**UFO Part**

![Ship Part](https://github.com/emrlk/ReasonED/assets/114199489/82eebaaf-4130-4566-8053-f6d39aaf7f66)

Example Claim: "They must've gone extinct somehow, there is no way they got off of this planet."

**Pack of Seeds**

![Plant Seeds](https://github.com/emrlk/ReasonED/assets/114199489/a4fcd84c-38c0-4565-a5e9-a79ec9bb148a)

Example Claim: "The aliens must've run out of food, that is why they're no longer here."

**_Planet 3: Crystal Planet_**

**Crystal Bug**

![Crystal Bug](https://github.com/emrlk/ReasonED/assets/114199489/2281125c-2085-4f39-9ee8-29573eb84e4d)

Example Claim: "There is probably no animal life left on this planet if everything is made out of crystals."

**Crystal Egg**

![Fossilized Crystal Egg](https://github.com/emrlk/ReasonED/assets/114199489/bc5ce331-8c0f-4c0c-818f-a7a390358406)

Example Claim: "The life on this planet must have carved their offspring from the resources on the planet."

**Crystal Skull**

![Crystal Skull](https://github.com/emrlk/ReasonED/assets/114199489/85344792-a8a0-49c9-9779-32c13e8a0928)

Example Claim: "All life on this planet must've been very small given what they're made out of."

**Crystal Tree Sapling**

![Sapling](https://github.com/emrlk/ReasonED/assets/114199489/8ddecf3f-5a0d-4fdb-b04b-2d8bca6ae2a9)

Example Claim: "Everything here is made of crystals, there is no foliage to be found here on a crystal planet."

**Colorful Crystal Shards**

![Crystal Rocks](https://github.com/emrlk/ReasonED/assets/114199489/1048178c-8054-47b2-b643-ce455fa7c27f)

Example Claim: "Everything so far is purple! Everything on this planet is purple!"

**Glowing Crystals**

![Glowing Crystals](https://github.com/emrlk/ReasonED/assets/114199489/e7b6576d-9c78-412c-8fc4-44f0c802a983)

Example Claim: "Crystals only refract light, so the wildlife relied on the sun for energy and light."