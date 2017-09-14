**Master Data Management for Agriculture, Food and Nutrition using Blockchains (author: Erick Antezana)**

**Keywords:** master data, ontologies, semantic web, blockchain, FAIR, data governance, data stewardship.

**Motivation**: agricultural data has a strong need to trace biological material (e.g. seeds, samples, plants) for not only R&D purposes but also to comply to regulations while commercializing biotech products. Nowadays, there are too many databases, which are not typically integrated, storing traceable data around agricultural data (e.g. to trace contaminants by driving down the time to find out its origin). Those databases keep different degrees of detail (e.g. data owner, type of data, status of the data); this fact complicates the querybility potential and further data analysis (e.g. QA, labelling). Moreover, keeping trace of biological material and their data from the very beginning (lab experiment) till it makes it to the market is very relevant as the IDs typically change, the actions are not well traced, the users are not recorded, and so forth. Thus, having a technology that could decentralise the management of “transactions” is vital. Such a resource should not rely on a central body that manages the “trust” of information but on the community around it, who should be able to transparently access the data details including the owners of the data details as well as its attributes (e.g. location, degree of completeness, degree of quality, specifications, data ownership). 

**What is blockchain?**

It is a distributed technology allowing users to deal assets (e.g. data) without intermediaries. The deal is recorded into a digital ledger shared among the users taking part in that deal. Such a ledger keeps transparent/open views (e.g. data owner) on each transaction (which would define a concrete block within the entire chain). Each transaction is recorded in such a descentralised ledger, which is replicated across the chain participants. Once a transaction is recorded, using cryptographic techniques, it cannot be modified. Thus, traceability and provenance are often associated to this technology model.

**What is a Smart Contract?**

Smart contracts are digital contracts, agreed upon by the chain participants, that provide controlled manipulation of the ledger.

A **consensus** is said to be reached when the ledger contents is in sync in all participants chains. Participants are the ones approving transactions, which will make it into the entire chain.

**Users**: different users might benefit from this technology indirectly and transparently.  

**Architecture**:

**Roles**: 

**Quantifying knowledge:** The model proposed encompasses a **value** assigned to each piece of data asset. This is inspired by the Bitcoin model where currency gets a **value** according to economic markets. Within the Life Science, value is typically associated to the quality resources, e.g. highly-curated databases are of great value as they are the result of a quality assurance process.

**Current solution providers:**

* Ethereum: https://www.ethereum.org/ 
* QTUM: https://qtum.org/en/
* https://ripple.com/
* https://boscoin.io/en/home/
* https://hyperledger-fabric.readthedocs.io/en/latest/blockchain.html

**Discussion**: 

**Pros**:

* **Empowered users**: data scientists have been typically asking for better controlling their assets: data, results, analysis, reports, … and they prefer to have such a control instead of trusting a third-party.
Timely processing: no overhead or less overhead as no (or minimal) third-party acknowledgement is needed to confirm a transaction.
* **Transparent logs**: all actions are recorded and no one can alter or delete them
* **Less transaction costs** due to less parties involved in the process
* **Blockchains** make your data [F.A.I.R.](https://www.nature.com/articles/sdata201618) 

**Cons:**
* ****Security**** aspects have been highlighted as a risk users wouldnt like to face (over 1 bllion bitcoins were stolen/hacked in the last 5 years). 
* **Performance** of transactions could be an issue while dealing with a large blockchains expected to support several actions per second.
* **Privacy** of transactions: people might want to keep their actions (and data assets) not known by others.
* No **use cases** showing real benefit are available
* It is **not a well understood** technology: there is minimal effort to get this  technology concepts digestible by newcomers. Thus, many people don’t trust it.	

**Open questions and not yet tackled issues:**

* Define a reward strategy and model for each major data asset
* How to deal with data assets speculation?
* Trends (e.g. new technologies, new discoveries) will influence the way this "knowledge currency" evolves over time. Which are the variables to take into account?
* Should there be a global governing body (e.g. analogous to stock exchange) around this "currency"?
* ...

**Conclusion**:

Blockchain technology is nowadays more than a buzzword that has been attracting communities who were looking for innovative ways to solve certain problems such as the traceability of data assets. Agriculture is one of those communities that is also expecting to better manage data assets. 
 

