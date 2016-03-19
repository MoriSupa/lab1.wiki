
When we got this repository, we have the following observations:
1. Magic Number **Infests** nearly everywhere.
2. **Redundant** Classes.(Why should we have so many classes with only similar structure and of little usage?)
3. Main.java is disgusting(with no offense, but it is **in virtue**.)

According these observations, we re-structured the whole project in such a way:

--**main**--

  -- **handler(i.e controller)**: to operate data 

     ****retriever**** to fetch data

     ****parser**** to process order

     ****accounter**** to compute cost

  -- **model**

     ****beverage****

--**test**--

  for retriever,parser,accounter(respectively)


 

