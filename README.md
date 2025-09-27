import React from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button";

const categories = [ { title: "Avengers Gear", items: [ { name: "Iron Man Suit", price: "$5,000,000" }, { name: "Arc Reactor", price: "$2,000,000" }, { name: "Spider-Man Suit", price: "$1,200,000" }, { name: "Captain America Shield", price: "$850,000" }, { name: "Hawkeye Bow & Arrows", price: "$200,000" }, { name: "Black Widow Stingers", price: "$150,000" }, ], }, { title: "Asgardian Relics", items: [ { name: "Mjolnir", price: "$999,999" }, { name: "Stormbreaker", price: "$1,200,000" }, { name: "Bifrost Sword", price: "$3,000,000" }, { name: "Loki’s Scepter", price: "$2,500,000" }, ], }, { title: "Wakandan Tech", items: [ { name: "Black Panther Vibranium Suit", price: "$10,000,000" }, { name: "Vibranium Shoes", price: "$1,000,000" }, { name: "Winter Soldier Vibranium Arm", price: "$3,000,000" }, ], }, { title: "Mystic Arts", items: [ { name: "Sling Ring", price: "$100,000" }, { name: "Cloak of Levitation", price: "$750,000" }, { name: "Eye of Agamotto", price: "$2,000,000" }, { name: "Darkhold", price: "$900,000" }, ], }, { title: "Cosmic & Infinity", items: [ { name: "Infinity Stones Set", price: "$50,000,000" }, { name: "Thanos Gauntlet", price: "$20,000,000" }, { name: "Thanos Sword", price: "$12,000,000" }, { name: "Ultron AI Core", price: "$8,000,000" }, ], }, { title: "Firearms & Tactical Gear", items: [ { name: "Black Widow Pistols", price: "$120,000" }, { name: "Winter Soldier Assault Rifle", price: "$350,000" }, { name: "Falcon Dual SMGs", price: "$250,000" }, { name: "SHIELD Rifle", price: "$400,000" }, { name: "Hydra Pulse Gun", price: "$500,000" }, { name: "Rocket Raccoon Heavy Gun", price: "$1,000,000" }, { name: "Star-Lord Quad Blasters", price: "$750,000" }, ], }, { title: "Stark Vehicles & Arsenal", items: [ { name: "Quinjet", price: "$30,000,000" }, { name: "Helicarrier", price: "$150,000,000" }, { name: "Stark Missiles", price: "$5,000,000" }, { name: "Stark Armored Car", price: "$2,000,000" }, ], }, ];

export default function PiyushKingdom() { const handleOrder = (item) => { alert(Order successful! You will get your ${item} soon. 🚀); };

return ( <div className="min-h-screen bg-gradient-to-br from-black via-purple-900 to-black text-white p-6"> <h1 className="text-4xl font-bold text-center mb-10 animate-pulse"> Welcome to Piyush Kingdom ⚡ </h1>

<div className="grid gap-10">
    {categories.map((cat, idx) => (
      <div key={idx}>
        <h2 className="text-2xl font-semibold mb-6 text-center border-b pb-2">
          {cat.title}
        </h2>
        <div className="grid md:grid-cols-3 gap-6">
          {cat.items.map((item, i) => (
            <Card
              key={i}
              className="bg-gray-900 border-purple-600 shadow-lg shadow-purple-500/30 hover:scale-105 transition"
            >
              <CardContent className="p-6 flex flex-col items-center">
                <h3 className="text-lg font-bold mb-2">{item.name}</h3>
                <p className="text-purple-300 mb-4">{item.price}</p>
                <Button
                  className="bg-purple-700 hover:bg-purple-500"
                  onClick={() => handleOrder(item.name)}
                >
                  Order Now
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
      </div>
    ))}
  </div>

  <footer className="text-center mt-16 text

