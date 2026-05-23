# TypeORM

Midway 中使用 TypeORM 的核心 API 参考。

> 包名：`@midwayjs/typeorm`，旧包名 `@midwayjs/orm` 已废弃。

## 安装

```bash
npm i @midwayjs/typeorm@3 typeorm --save
```

数据库驱动（按需选择）：

```bash
npm install mysql --save          # MySQL / MariaDB，也可用 mysql2
npm install pg --save             # PostgreSQL / CockroachDB
npm install sqlite3 --save        # SQLite
npm install mssql --save          # SQL Server
npm install sql.js --save         # sql.js
npm install oracledb --save       # Oracle
npm install mongodb --save        # MongoDB（实验性，建议用 mongoose）
```

## 引入组件

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as orm from '@midwayjs/typeorm';
import { join } from 'path';

@Configuration({
  imports: [
    orm,
  ],
  importConfigs: [
    join(__dirname, './config'),
  ],
})
export class MainConfiguration {}
```

## 配置数据源

### 单数据库

```typescript
// src/config/config.default.ts
import { Photo } from '../entity/photo.entity';

export default {
  typeorm: {
    dataSource: {
      default: {
        type: 'mysql',
        host: '127.0.0.1',
        port: 3306,
        username: 'root',
        password: '123456',
        database: 'test',
        synchronize: false,   // 生产环境务必 false
        logging: false,
        entities: [Photo],    // 实体类数组，也支持通配字符串
      },
    },
  },
};
```

### SQLite 示例

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        type: 'sqlite',
        database: path.join(__dirname, '../../test.sqlite'),
        synchronize: true,
        logging: true,
      },
    },
  },
};
```

### 多数据库

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        type: 'sqlite',
        database: join(__dirname, '../../default.sqlite'),
      },
      test: {
        type: 'mysql',
        host: '127.0.0.1',
        port: 3306,
      },
    },
    defaultDataSourceName: 'default', // 可选，指定默认数据源
  },
};
```

### entities 扫描写法

```typescript
entities: [
  'entity',                    // 特定目录
  '**/*.entity.{j,t}s',       // 通配加后缀匹配
]
```

## 实体定义（Entity）

### 基本实体

```typescript
// entity/photo.entity.ts
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity('photo')  // 参数可选，指定表名
export class Photo {

  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column('text')
  description: string;

  @Column()
  filename: string;

  @Column('double')
  views: number;

  @Column()
  isPublished: boolean;
}
```

### 主键装饰器

| 装饰器 | 说明 |
| --- | --- |
| `@PrimaryColumn()` | 手动主键 |
| `@PrimaryGeneratedColumn()` | 自增主键 |

### 特殊列装饰器

| 装饰器 | 说明 |
| --- | --- |
| `@CreateDateColumn()` | 自动插入创建时间 |
| `@UpdateDateColumn()` | 自动更新修改时间 |
| `@VersionColumn()` | 自动递增版本号 |
| `@DeleteDateColumn()` | 软删除时间 |

```typescript
@CreateDateColumn({ type: 'timestamp' })
createdDate: Date;
```

### 列值转换（Transformer）

```typescript
import * as dayjs from 'dayjs';

const dateTransformer = {
  from: (value: Date | number) => {
    return dayjs(typeof value === 'number' ? value : value.getTime()).format('YYYY-MM-DD HH:mm:ss');
  },
  to: () => new Date(),
};

@Entity()
export class Photo {
  @CreateDateColumn({ type: 'timestamp', transformer: dateTransformer })
  createdAt: Date;
}
```

## 注入 Repository

```typescript
import { Provide } from '@midwayjs/core';
import { InjectEntityModel } from '@midwayjs/typeorm';
import { Repository } from 'typeorm';
import { Photo } from '../entity/photo.entity';

@Provide()
export class PhotoService {

  @InjectEntityModel(Photo)
  photoModel: Repository<Photo>;

  // 多数据源时指定数据源名
  // @InjectEntityModel(User, 'test')
  // testUserModel: Repository<User>;
}
```

## CRUD 操作

### 插入

```typescript
async savePhoto() {
  let photo = new Photo();
  photo.name = 'Me and Bears';
  photo.description = 'I am near polar bears';
  photo.filename = 'photo-with-bears.jpg';
  photo.views = 1;
  photo.isPublished = true;

  const photoResult = await this.photoModel.save(photo);
  console.log('photo id = ', photoResult.id);
}
```

### 查询

```typescript
async findPhotos() {
  // 查全部
  let allPhotos = await this.photoModel.find({});

  // 条件查单条
  let firstPhoto = await this.photoModel.findOne({ where: { id: 1 } });

  // 条件查多条
  let allViewedPhotos = await this.photoModel.find({ where: { views: 1 } });

  // 查询并返回总数
  let [allPhotos, photosCount] = await this.photoModel.findAndCount({});
}
```

### 更新

```typescript
async updatePhoto() {
  let photoToUpdate = await this.photoModel.findOne({ where: { id: 1 } });
  photoToUpdate.name = 'Me, my friends and polar bears';
  await this.photoModel.save(photoToUpdate);
}
```

### 删除

```typescript
async deletePhoto() {
  // remove：删除实体对象
  await this.photoModel.remove(photo);
  await this.photoModel.remove([photo1, photo2, photo3]);

  // delete：按 id 或条件删除
  await this.photoModel.delete(1);
  await this.photoModel.delete([1, 2, 3]);
  await this.photoModel.delete({ name: 'Timber' });

  // 软删除
  await this.photoModel.softDelete(1);
  await this.photoModel.restore(1);
}
```

## 关联关系

### 一对一（OneToOne）

```typescript
// photoMetadata.entity.ts
import { Entity, Column, PrimaryGeneratedColumn, OneToOne, JoinColumn } from 'typeorm';
import { Photo } from './photo.entity';

@Entity()
export class PhotoMetadata {
  @PrimaryGeneratedColumn()
  id: number;

  @Column('int')
  height: number;

  @Column('int')
  width: number;

  @OneToOne(() => Photo)
  @JoinColumn()
  photo: Photo;
}
```

双向关联：

```typescript
// Photo 实体中添加
@OneToOne(() => PhotoMetadata, metadata => metadata.photo)
metadata: PhotoMetadata;
```

级联保存：

```typescript
@OneToOne(() => PhotoMetadata, metadata => metadata.photo, {
  cascade: true,
})
metadata: PhotoMetadata;
```

### 多对一 / 一对多（ManyToOne / OneToMany）

```typescript
// author.entity.ts
@Entity()
export class Author {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Photo, photo => photo.author)
  photos: Photo[];
}

// photo.entity.ts 中添加
@ManyToOne(() => Author, author => author.photos)
author: Author;
```

### 多对多（ManyToMany）

```typescript
// album.entity.ts
@Entity()
export class Album {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @ManyToMany(() => Photo, photo => photo.albums)
  @JoinTable()
  photos: Photo[];
}

// photo.entity.ts 中添加
@ManyToMany(() => Album, album => album.photos)
albums: Album[];
```

### 加载关联关系

```typescript
// find 方式
let photos = await this.photoModel.find({ relations: ['metadata'] });

// QueryBuilder 方式
let photos = await this.photoModel
  .createQueryBuilder('photo')
  .innerJoinAndSelect('photo.metadata', 'metadata')
  .getMany();
```

## QueryBuilder

```typescript
let photos = await this.photoModel
  .createQueryBuilder('photo')
  .innerJoinAndSelect('photo.metadata', 'metadata')
  .leftJoinAndSelect('photo.albums', 'album')
  .where('photo.isPublished = true')
  .andWhere('(photo.name = :photoName OR photo.name = :bearName)')
  .orderBy('photo.id', 'DESC')
  .skip(5)
  .take(10)
  .setParameters({ photoName: 'My', bearName: 'Mishka' })
  .getMany();
```

## Event Subscriber

```typescript
import { EventSubscriberModel } from '@midwayjs/typeorm';
import { EntitySubscriberInterface, InsertEvent, UpdateEvent, RemoveEvent } from 'typeorm';

@EventSubscriberModel()
export class EverythingSubscriber implements EntitySubscriberInterface {

  beforeInsert(event: InsertEvent<any>) {
    console.log('BEFORE ENTITY INSERTED: ', event.entity);
  }

  afterInsert(event: InsertEvent<any>) {
    console.log('AFTER ENTITY INSERTED: ', event.entity);
  }

  beforeUpdate(event: UpdateEvent<any>) { /* ... */ }
  afterUpdate(event: UpdateEvent<any>) { /* ... */ }
  beforeRemove(event: RemoveEvent<any>) { /* ... */ }
  afterRemove(event: RemoveEvent<any>) { /* ... */ }
  afterLoad(entity: any) { /* ... */ }
}
```

配置中注册：

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        entities: [Photo],
        subscribers: [EverythingSubscriber],
      },
    },
  },
};
```

## 获取 DataSource

```typescript
// 方式一：注入管理器
import { TypeORMDataSourceManager } from '@midwayjs/typeorm';

const dataSourceManager = await container.getAsync(TypeORMDataSourceManager);
const conn = dataSourceManager.getDataSource('default');
console.log(dataSourceManager.isConnected(conn));

// 方式二：装饰器注入（v3.8.0+）
import { InjectDataSource } from '@midwayjs/typeorm';
import { DataSource } from 'typeorm';

@InjectDataSource()
defaultDataSource: DataSource;

@InjectDataSource('default1')
customDataSource: DataSource;
```

## 事务

```typescript
import { TypeORMDataSourceManager } from '@midwayjs/typeorm';

@Provide()
export class UserService {

  @Inject()
  dataSourceManager: TypeORMDataSourceManager;

  async updateUser(user: UserDTO) {
    const dataSource = this.dataSourceManager.getDataSource('default');
    await dataSource.transaction(async (transactionalEntityManager) => {
      await transactionalEntityManager.save(UserDTO, user);
    });
  }
}
```

## CLI 工具

```bash
# 检查安装
npx mwtypeorm -h

# 创建空 Entity
npx mwtypeorm entity:create src/entity/User

# 生成 Migration（需配置 migrations 路径）
npx mwtypeorm migration:generate -d ./src/config/config.default.ts src/migration/photo
```

Migration 配置：

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        entities: ['**/entity/*.entity{.ts,.js}'],
        migrations: ['**/migration/*.ts'],
      },
    },
  },
};
```

## 常见配置

### 时区（MySQL）

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        type: 'mysql',
        timezone: '+08:00',
      },
    },
  },
};
```

### 时间列返回字符串

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        dateStrings: true,  // 仅 MySQL 生效
      },
    },
  },
};
```

### 指定 mysql2 驱动

```typescript
export default {
  typeorm: {
    dataSource: {
      default: {
        type: 'mysql',
        driver: require('mysql2'),
      },
    },
  },
};
```

### 关闭日志

```typescript
export default {
  typeorm: {
    default: { logging: false },           // 所有数据源关闭
    dataSource: {
      default: { logging: false },         // 单个数据源关闭
    },
  },
};
```
