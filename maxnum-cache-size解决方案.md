
### 在context.xml中加上
     
      <Context>

      <WatchedResource>WEB-INF/web.xml</WatchedResource>
      <WatchedResource>${catalina.base}/conf/web.xml</WatchedResource>
       <!-- add this one  -->
      <Resources cachingAllowed="true" cacheMaxSize="100000" />
     
      </Context>