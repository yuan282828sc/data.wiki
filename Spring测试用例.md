@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations={"classpath:config/spring-*.xml"})  
@TransactionConfiguration(transactionManager="transactionManager"
,defaultRollback=false)
@Transactional