# 常见问题答疑

**Q1**：拥有brc如何换取Cookie

**A**：通过内置撮合系统换取，在没有Cooike的情况下挂市价买Cooike，数量给0，price为总价

**Q2**：交易手续费如何收取

**A**：按照交易类型收取，手续费在1枚Cookie的万分之一到万分之五浮动

**Q3**：现阶段的BRCSDK有哪些版本

**A**：目前只支持C++

**Q4**：RPC接口是否有设置密码，解锁功能。

**A**：RPC目前没有这个功能，发送交易只能通过sendRawtransaction发送，发送的数据内容为账户私钥签名过后的数据

**Q5**：命令行钱包怎么使用。

**A**：查看github[文档](https://github.com/BaerChain/cpp-lsac/wiki/BearChain-%E5%9C%A8%E7%BA%BF%E9%92%B1%E5%8C%85%E4%BD%BF%E7%94%A8 "文档")，交易RPC接口文档  

**Q6**：brc和cook是如何进行兑换的。

**A**：通过内置撮合系统

**Q7**：启动失败报错exdberror, 如何解决。

**A**：删除掉db重新同步区块

**Q8**：如何查询自己未被撮合的订单

**A**：详见github文档Baerchain撮合系统RPC接口[文档](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%AE%E5%90%88%E7%B3%BB%E7%BB%9FRPC%E6%8E%A5%E5%8F%A3 "文档")