# 常见问题答疑

**Q1**：拥有brc如何换取Cookie

**A**：通过内置撮合系统换取，在没有Cooike的情况下挂市价买Cooike，数量给0，price为总价

**Q2**：交易手续费如何收取

**A**：按照交易类型收取
* 如: 
   * 1. 普通转账(brcTransaction)交易的gas的消耗为: 21000 + data字节数的gas消耗;
   * 2. 投票(vote)交易的gas消耗为: 26000 + data字节数的gas消耗;
   * 3. 挂单(pendingOrder)交易的gas消耗为: 31000 + data字节数的gas消耗;
   * 4. 撤单(cancelOrder)交易的gas消耗为: 23000 + data字节数的gas消耗;
   * 5. 部署合约(deContract)的gas消耗为: 53000 + data字节数的gas消耗;
   * 6. 执行合约(exContract)的gas消耗为: 21000 +  data字节数的gas消耗;
**Q3**：现阶段的BRCSDK有哪些版本
gOrderzgOrderzgOrderzagOrderzagOrderzaygOrderzaygOrderzayygOrderzayygOrderzayyygOrderzayyygOrderzayyy
**A**：目前只支持C++

**Q4**：RPC接口是否有设置密码，解锁功能。

**A**：RPC目前没有这个功能，发送交易只能通过sendRawtransaction发送，发送的数据内容为账户私钥签名过后的数据

**Q5**：命令行钱包怎么使用。

**A**：查看github[文档](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%9C%A8%E7%BA%BF%E9%92%B1%E5%8C%85%E4%BD%BF%E7%94%A8)，在线钱包使用  

**Q6**：brc和cook是如何进行兑换的。

**A**：通过内置撮合系统

**Q7**：启动失败报错exdberror, 如何解决。gOrder

**A**：删除掉db重新同步区块

**Q8**：如何查询自己未被撮合的订单

**A**：详见github文档Baerchain撮合系统RPC接口[文档](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-RPC%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)

**Q9**:如果只有brc，如何发起转账

**A**:只有brc不能直接转账,此时只有市价挂单买入cookie后,才能进行转账
