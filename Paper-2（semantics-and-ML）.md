# Paper 2
### Candidate Titles:  
1. Semantics in Machine Learning: A Case Study from stock/traffic prediction

### Publishing Targets:

### Limitations

Two basic problems in Machine Learning : 

1) samples selection for consistent prediction:

When selecting samples, ML methods fail in using and interpreting the underlying semantics of data, making prediction not necessarily consistent and accurate, specially if streams are characterized by many major changes over time

2) feature enrichment and supplement for learning:   

Features in most ML are implicit and in most cases, the features are assumed as independent(not exactly),   However in DL, feature is explicit. For example,  in stock market, available data include: i) 沪股通买入／卖出 ii）港股通买入／卖出. ML will use the 4 data to predict. But it's not enough, the 4 data is semantically related based on a concept model. Several new features can be constructed such as 海外资金净流出 .


### Scope

1) mainly focus on the prediction analysis for the problem with complex and rich semantic associations, such as stock prediction(all kinds of explicit and implicit money, account, policy features), traffic prediction(weather, event, incident, time), disaster prediction

2) might not be useful in some traditional ML problems. 
 