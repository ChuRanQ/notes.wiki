   数据库存储引擎是数据库底层软件组织，数据库管理系统使用数据引擎进行创建、查询、更新和删除数据。不同的存储引擎提供不同的存储机制、索引技巧、锁定水平等功能。

| Feature | MyISAM| Memory | InnoDB | Archive |
| - | - | - | - | - |
| B-tree indexes | Yes | Yes | Yes | No |
| Backup/point-in-time recovery | Yes | Yes | Yes | Yes |
| Cluster database support | No | No | No | No |
| Clustered indexes | No | No | Yes | No |
| Compressed data | Yes | No | Yes | Yes |
| Data caches | No | N/A | Yes | No |
| Encrypted data | Yes | Yes | Yes | Yes |
| Foreign key support | No | No | Yes | No |
| Full-text search indexes | Yes | No | Yes | No |
| Geospatial data type support | Yes | No | Yes | Yes |
| Geospatial indexing support | Yes | No | Yes | No |
| Hash indexes | No | Yes | No | No |
| Index caches | Yes | N/A | Yes | No |	
| Locking granularity | Table | Table | Row | Row |
| MVCC | No | No | Yes | No |
| Replication support | Yes | Limited (note 8) | Yes | Yes |
| Storage limits | 256TB | RAM | 64TB | None |
| Transactions | No | No | Yes | No |

### 数据库事务
* 读未提交（read-uncommitted），可能出现脏读。
* 不可重复读（read-committed），不可重复读。（MVCC）
* 可重复读（repeatable-read），可能出现幻读。（MVCC）
* 串行化（serializable）


		

		