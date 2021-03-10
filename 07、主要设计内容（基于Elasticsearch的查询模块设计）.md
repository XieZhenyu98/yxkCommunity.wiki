### 基于Elasticsearch的查询模块设计
&emsp;&emsp;Elasticsearch 是一个分布式可扩展的实时搜索和分析引擎,一个建立在全文搜索引擎 Apache Lucene(TM) 基础上的搜索引擎.当然 Elasticsearch 并不仅仅是 Lucene 那么简单，它不仅包括了全文搜索功能，还可以进行以下工作:
- 分布式实时文件存储，并将每一个字段都编入索引，使其可以被搜索。
- 实时分析的分布式搜索引擎。
- 可以拓展到上百台服务器，处理PB级别的结构化或非结构化数据。

&emsp;&emsp;使用传统的MySQL做查询当数据库中的文档数仅仅上万条时，关键词查询就比较慢了。如果一旦到企业级的数据，响应速度就会更加不可接受。在数据库做模糊查询时，如LIKE语句，它会遍历整张表，同时进行字符串匹配。例如，当在数据库查询“篮球”时，数据库会在每一条记录去匹配“篮球”这两字是否出现。实际上，并不是所有记录都包含“篮球”，所以做了很多无用功。这些步骤都不高效，而且随着数据量的增大，消耗的资源和时间都会线性的增长。

&emsp;&emsp;而使用Elasticsearch之后，这个问题就可以被很好解决，TB级数据在毫秒级就能返回检索结果，很好地解决了痛点。

&emsp;&emsp;在做中文搜索时，使用传统的组合词检索在数据库是很难完成的。比如，当用户搜索“学校澡堂”时，数据库通常只能把这四个字去进行全部匹配。可是在文本中，可能会出现“学校的澡堂今天晚上停止热水供应”，这个时候就没有结果了。原因是因为数据库并不支持做分词，如果人工开发去实现分词，费时又费力。

&emsp;&emsp;而使用Elasticsearch之后，就不会太过于关注分词的问题，因为Elasticsearch支持中文分词插件，很好的解决了这个问题。这是因为当用户使用Elasticsearch进行搜索时，Elasticsearch就会自动帮他分好词了。比如输入的“学校澡堂”，Elasticsearch就会自动做两件事。第一件，将“学校澡堂”分词成“学校”和“澡堂”，第二件就是查找包含着两个词的文档。

&emsp;&emsp;Elasticsearch还很好的支持相关性搜索，比如当用户搜索“学校澡堂”时，带有“学校澡堂”的信息就比只包含“学校”和“澡堂”的信息排得更靠前。本次设计的Elasticsearch的使用流程图如图7所示。

![Elasticsearch操作流程](https://img-blog.csdnimg.cn/20210310165107368.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM5MzU2OTA0,size_16,color_FFFFFF,t_70)