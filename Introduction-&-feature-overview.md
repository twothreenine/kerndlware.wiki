### Motivation
By starting foodcoops (= food cooperations) together with friends, neighbors, and like-minded people, you can make your food supply independent from supermarkets and enlarge your power as a consumer. You can gain insight into the production of your food and learn to know growers and processors personally instead of just buying stuff from anonymous companies. Together, you can support small-scale and family-run suppliers who are on the brink of extinction because they might not be able to provide considerable amounts for large companies. As a non-profit, private, and closed group you are not bound to pedantry hygienic restrictions, so you can buy dry goods in bulk bags from which the participants can fill their brought in boxes, reducing packaging waste and also reducing the packaging effort for the producer. Often the products are cheaper this way, so you can save money or convince people who think they don't have enough income to buy organic food to join the foodcoop.

Why isn't this the common way we get our food? Actually, for some people, it is. I don't know if the number is increasing or decreasing, as many new projects are founded, while some older groups diminish. Nonetheless, many groups say they just can't afford more participants, because of the organizing work that would have to been taken care of. This is usually the limiting factor.

So what can we do to reduce the effort we have to put into the organization?
One measurement is to let computer programs help you with it. Sadly, there is no software designed for stock-based foodcoops. There are some for foodcoops with direct distribution (parcels split directly when delivered), to list some: Foodcoopshop, Buygether, Foodsoft. Only the last one supports stock, but with very marginal features and not in a user-friendly way.

That's why we want to write a software focussed on the needs of groups who buy goods in **wholesale quantities** from **many individual suppliers**, supporting **bulk** goods that can be taken by the participants in **any amount**, for example in brought in containers.

Of course, it won't be limited on food. It can be used by any purchasing group, no matter what type of goods get bought.

### Preliminary remarks
I am experienced in organizing stock-based dry foodcoops as I have co-founded two such projects in Munich, Germany in 2013 and 2014. For these purposes, I have written a group of excel spreadsheets as a sort of accounting program, but with increasing complexity and amounts of data, they get overcharged. Therefore I'd like to use my experience to co-develop a complex, yet user-friendly program that provides all the requested features.

I'm a novice at coding in general and I don't have professional knowledge about business economics. My key skill is in the experience with foodcoops. In the past, there was a collaborator who taught me much about coding, but he left the project meanwhile. I can write a lot of the code on my own now (esp. when it comes to duplicate code patterns, haha) but still I often need help. So I'd like to invite other people to join coding and help me with technical economic terms, as well. Since 2017, I live in Graz, Austria.

In my experience, administration and management is the hardest part (compared to participation) in working with a foodcoop software like this. Often the people who organize orders do not know the program on a technical level, so the challenge is to include useful and complex managing features while keeping it simple and clear for users who just want to participate in an order or buy something from the storage stock.

We imagine a trust-based group of people with some organizing, some only participating. The software would be used mainly on a computer in the storage room of the foodcoop. When participants take goods from the storage, they need to write down what they take -- using our software, they would note it directly into the software.

In this document, I try to describe how the software should work when it is finished.
It does _not_ mean the features are implemented and ready to use.

### What our financial system looks like
When a new participant gets registered, he/she pays a depositation once, e.g. 100 €. When he leaves the foodcoop, the depositation can be paid out. To buy goods from the storage, a participant first needs to pay in once more: Filling up his balance. The value of the good he takes from the storage then will be subtracted from his account's balance and when it is empty, he needs to make his next inpayment.

### Payment methods
The foodcoop can decide which payment methods can be used. You can open a bank account and say that the members shall make their inpayments as giro transfers. But you can also use a cashbox and/or a safe, if you are a really trust-based group. Or you can use all of those simultaneously -- you can define as many **money boxes** as you want. (if you know a better term for this class of objects, including bank accounts, please tell us)
You must choose one currency as anchor currency, yet other currencies can be allowed. Technically, you can define anything as a currency, so you can also support regional currencies or create your own internal currency. But we don't know if we can handle fluctuating conversion rates. Each currency should have a fixed conversion rate into the anchor currency.

### Cash flow
Depositation and balance from all the members are in the same pot (or pots) of money. They are _not_ separated. A depositation simply charges money from the account's balance and credits it as deposit.
All that money can be used to fill up the storage with goods from the suppliers, and to pay expenditures like devices and rent for the storage room.

### Accounts, persons, and virtual users
We distinguish between a user and his/her account. A user can either be a person or a virtual user (such as a bot). Every user can be tied to multiple accounts, as well as every account can be tied to multiple users.
Every account can have multiple pay-phases which define how much the account contributes to shared costs or as a membership fee in a specific period of time.

### Transactions
The software handles various foodcoop-internal transactions:
* taking: a member takes a good from the storage, charged from his balance
* restitution: a member gives a good back to the storage, credited to his balance
* inpayment: a member pays in cash or via giro transfer, credited to his balance
* depositation: simply a transcription from balance to deposit, seperated from an actual inpayment
* transcription to balance: transcription from deposit to balance, so it's like an un-depositation
* payout: a participant gets paid out cash or via giro transfer, charged from his balance
* transfer: transferring balance internally, from one account to another, seperated from an actual inpayment
* sharings: a participant divides an amount of money between a group of participants, possible including the originator's account itself; will be charged from resp. credited to each participating account's balance.
  * cost sharing: The originator shares an expenditure, so he gets back money from the participants. His balance gets credited, while others' balances get charged with their respective share.
  * proceeds sharing: If someone receives a benefit in the name of the group, e.g. sells a device, he can split the amount between a group of participants. His balance will get charged, the paricipants' balance credited.
  * donation: A special type of proceeds sharing where the originator account is excluded automatically
  * recovery: A special type of cost sharing where the originator account is excluded automatically (does anybody know a better term for this?)
* credit: An amount of money gets credited (positive amount) resp. charged (negative amount) from one account's balance. Used whenever an account shall receive money from the virtual main balance, including purchase of goods.
[not yet implemented:]
* regular membership fees (so it's up to you whether you use regular fees or distribute the share of costs directly every time an expenditure is been made)

### Goods: Batches & Consumables
Regarding the product stock, we want to divide between concrete **batches** and abstract **consumables**.
A batch is a specific delivery of one consumable from a specific supplier for a specific price, for example: The wholegrain wheat flour bought from Mr. Miller on July 18th, 2016 for a price of 1.40 €/kg.
A consumable on the other hand is sort of a category, but for a specific product, whose batches replace themselves. For example, "wholegrain wheat flour" could be one -- it can be supplied by various suppliers whose prices may differ. If you want to distinguish between different forms of wholegrain wheat flour and offer them coexistently to the participants, e.g. high-quality one from a local miller and cheap one from a wholesale trade, then you should create one consumable for each.

### Statistics
Both every batch and every consumable will have its own statistics, calculating the average consumption per month (or week, year etc). You can also define the period of time which the calculation shall regard. So you can look up the average consumption of e.g. wholegrain wheat flour since it has been available in the storage or just for e.g. the last ten months. Also, you can look up the average consumption of the single batches and e.g. compare if a higher price resulted in lower consumption; you can also calculate when the current batch's stock will be emptied (exhaustion date) and if it will exceed its date of expiry.

### Planning orders
A consumable's stock should be looked upon when an order is planned and you need to decide how much you order.
Regarding the ordering interval of the supplier, the storability of the consumable, its average consumption, and the parcels in which the consumable is offered by the supplier, the software will be able to suggest how much you should order of each consumable when you plan an order from a specific supplier.
The order can be opened to all participants to add goods of which they want to order a complete parcel for themselves (pre-order attachments).

### Offers
In the database, an **offer** is defined by a specific supplier, price, parcel and minimum quantity.
So if a supplier offers a consumable in 2 variants and for each 3 different parcels, 6 offers have to be created.
I imagine to use modules for specific price lists or online shops to import or update the offers automatically.

### Ratings
Each supplier and offer can be given ratings regarding the product quality or other features like regionality (distance), ecology of the company, etc. The features and how they will be rated can be defined by the user.

### Insertion
When a delivery arrives and some goods have to be inserted into the storage system, an insertion form can simplify this process. If the delivery has been planned as an order, the order's data can be transferred into the insertion sheet. Of course, goods can be added and deleted. For each good, a batch will automatically be created. General costs like transportation cost can be entered and splitted on the batches' prices according to the respective amounts, total costs, or in a manual way.

### Inventory/stocktaking
The software will calculate the current stock of each consumable and each batch automatically according to the takings. Nonetheless, you might want to verify and correct this data from time to time by manually counting/weighing each batch stock and aligning the data to the measurements. For this procedure, an inventory form sheet will help a lot.

You will be able to choose what to do with the difference in value: Either share the costs/benefits with all the accounts directly or charge it to a virtual account to which the users pay regular fees.

### Stock overview
This will be a page that shows a brief overview of the goods available in the storage room. It will be useful for both participants and organizers.

### Encyclopedia/Wiki
In this section, participants can read about the suppliers and about the goods in the foodcoop. Everyone can share and read recipes and things to know.

## Further account features
### Consumption estimation
When you found a new foodcoop or plan to buy new products, you might have no idea which amount you need of each consumable. Therefore, each user can fill out a form for his account and entry how much he'd propably consume of each consumable per month.
The delivered estimations will be projected onto the totality of accounts and show the organizers which amount can be bought of each consumable without exceeding its storability. As soon as significant statistics of the average consumption exist, they will be used in place of (or merged with) the estimations. 

### Make additional orders
A section in the account menu that shows which orders are planned and allows the participants to add goods they want to order additionally, as a whole package for themselves.

## Offline and online use
### Use without internet connection
A computer in a storage room often does not have any online connection. That's why we will make it optional to save the database locally on the computer or on a web server. The latter will enable lots of useful features I will describe in the following paragraphs, but we don't want to make it a requirement.

### Use from multiple computers and mobile devices
If you have a WiFi connection in your storage room (even without internet connection - you only need a connection between the main computer and other devices) it would be possible to run the software at multiple devices at the same time. So the participants don't have to wait in a row to enter their takings in the main computer. If organizers want to plan orders or administrate the data, they can do that on a separate device while participants are taking goods.

### Use from other places
If you use a web server, you can easily use the software from other places as well. This allows participants to look up the list of stored goods, plan their next collection in the storage room and read in the encyclopedia from any place where they have an internet connection. Organizers can also manage the data and plan orders from home or other places they meet.

### Exchange platform: Sharing information in a foodcoop network
When the program is able to be released, the next step would be to create a platform on which foodcoops can share their content, such as list of consumables, suppliers and (as far as the suppliers allow that) offers.

You can also imagine to share modifications of the software (plugins etc.) to be shared via such a platform. People from other countries could write translations for the software. It would also be useful to share auto-import plugins that feed data from specific onlineshops and price lists into the software as offers.