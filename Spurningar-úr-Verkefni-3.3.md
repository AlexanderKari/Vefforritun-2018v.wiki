1. Vefþjónustur eru byggðar á SOAP samskiptareglum. API er nýrri Microsoft framework sem hjálpar þér að byggja upp REST based interfaces. Svarið getur verið annaðhvort JSON eða XML, en það er engin leið til að búa til clients sjálfkrafa vegna þess að Web Api býður ekki upp á þjónustulýsingu eins og WSDL frá vefnum

2. JSON:
```javascript
{
"orders":{
    
       "pizza":[

            {"Crust_type":"orginal", 
             "Toppings":["cheese","pepperoni","garlic"],
             "Status":"cooking",
             "Costumer":["name","phone"]
            }
       ]
    }
}
```
XML:
```javascript
<?xml version="1.0" encoding="UTF-8" ?>
<orders>
  <pizza>
    <Crust_type>orginal</Crust_type>
    <Toppings>cheese</Toppings>
    <Toppings>pepperoni</Toppings>
    <Toppings>garlic</Toppings>
    <Status>cooking</Status>
    <Costumer>name</Costumer>
    <Costumer>phone</Costumer>
  </pizza>
</orders>
```
3. Í OSI MODEL eru 7 mismunandi lög og þau eru:
Layer 1: Physical Layer<br>
Layer 2: Data Link Layer<br>
Layer 3: Network Layer<br>
Layer 4: Transport Layer<br>
Layer 5: Session Layer<br>
Layer 6: Presentation Layer<br>
Layer 6: Presentation Layer<br>

4. Restful API er application program interface sem notar HTTP requests til að fá GET, PUT, POST og DELETE gögn.