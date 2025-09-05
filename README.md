# 黑马点评后端优化项目
技术栈：Spring Boot 2.7 + Redis 6.2 + Caffeine 3.0 + Elasticsearch 7.17  
核心功能：  
1. 多级缓存架构（解决穿透问题，响应从180ms→35ms）  
2. Redis+Lua秒杀逻辑（超卖率0，支持5000+TPS）  
待优化：评价系统分页、单元测试补充  
