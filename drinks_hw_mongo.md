## Коллекция "drinks" :
## use("drinks_store")
db.drinks.insertMany([
{ name: "apple juice", price: 3.5, strength: 0, manufacturer: "Schwarywald" },
{ name: "orange juice", price: 2.5, strength: 0, manufacturer: "WeserGold" },
{ name: "red wine", price: 11.0, strength: 15, manufacturer: "Fritz Haag"},
{ name: "light beer", price: 4.0, strength: 4,manufacturer: "Paulaner" },
{ name: "dark beer", price: 5.0, strength: 5, manufacturer: "Paulaner" },
{ name: "Sprite", price: 2.0, strength: 0, manufacturer: "Coca-Cola Company" },
{ name: "white wine", price: 10.0, strength: 10,manufacturer: "Guidal"},
{ name: "pepsi_cola", price: 2.0, strength: 0, manufacturer: "PepsiCo" },
{ name: "coca_cola", price: 2.0, strength: 0, manufacturer: "Coca-Cola Company" }
 ]);

 ## Cамый дорогой напиток:
db.drinks.find()
    .sort({ price: -1 })
    .limit(1);

## Топ три самых дешевых напитка:
db.drinks.find()
   .sort({ price: 1 })   
   .limit(3); 

   ## Название самого крепкого напитка:
 db.drinks.find()
    .sort({ strength: -1 }) 
    .limit(1);  


