#DB Hint
Check collation(MSSQL) and character encoding. Should be **UTF-8**.

##Oracle
1. DONT use Tomcat 6 and older (_DBCP (database pool) libraries in Tomcat were updated causing ClassCastExceptions (LOB)_)
2. JDBC drivers -> THIN

##MSSQL
1. Cas Sensitive Collation required
2. WAM on MS SQL Serveru

## Query timeout
Extract databaseSubsystemContext.xml from the confluence-x.x.x.jar that is in confluence/WEB-INF/lib/, and put a copy in confluence/WEB-INF/classes/. Edit confluence/WEB-INF/classes/databaseSubsystemContext.xml to add the defaultTimeout property to the "transactionManager" bean:

`<bean id="tenantedTransactionManager" class="org.springframework.orm.hibernate.HibernateTransactionManager" plugin:available="true">
       <property name="sessionFactory" ref="sessionFactory"/>
       <property name="defaultTimeout" value="120"/>
</bean>`

## Database connection pool
**= 60-80% of the number of threads that will be used in peak time**
Direct JDBC: confluence.cfg.xml -> `<property name="hibernate.c3p0.max_size">30</property>`

Data source: conf/server.xml -> `<Resource name="jdbc/confluence" auth="Container" type="javax.sql.DataSource" maxActive="50"/>` _For tomcat8 -> maxTotal parameter_


Setting HTTP threads: conf\server.xml -> default is 200. `maxThreads="75"`