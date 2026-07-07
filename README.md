# 500 NestJS Interview Questions & Answers (With Code Snippets)

> **Basic → Intermediate → Advanced → Expert**  
> A complete interview preparation guide for NestJS developers.

---

## Table of Contents

| Section | Topics | Questions |
|---------|--------|-----------|
| [Part 1](#part-1-fundamentals--basics) | Fundamentals & Basics | 1–100 |
| [Part 2](#part-2-core-building-blocks) | Core Building Blocks | 101–200 |
| [Part 3](#part-3-database--persistence) | Database & Persistence | 201–280 |
| [Part 4](#part-4-authentication--security) | Authentication & Security | 281–350 |
| [Part 5](#part-5-advanced-features) | Advanced Features | 351–430 |
| [Part 6](#part-6-testing--devops) | Testing & DevOps | 431–470 |
| [Part 7](#part-7-architecture--best-practices) | Architecture & Best Practices | 471–500 |

---

## Part 1: Fundamentals & Basics

### Q1. What is NestJS?

**Answer:** NestJS is a progressive Node.js framework for building efficient, scalable server-side applications. It uses TypeScript by default and combines OOP, FP, and FRP patterns. Built on Express (or Fastify), it provides an Angular-inspired architecture with modules, controllers, providers, and dependency injection.

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}
bootstrap();
```

---

### Q2. What are the main building blocks of NestJS?

**Answer:** The six core building blocks are:
1. **Modules** – organize code
2. **Controllers** – handle HTTP requests
3. **Providers/Services** – business logic
4. **Pipes** – transform/validate input
5. **Guards** – authorization
6. **Interceptors** – cross-cutting concerns (logging, caching)

```typescript
@Module({
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

---

### Q3. How do you create a new NestJS project?

**Answer:** Use the Nest CLI:

```bash
npm i -g @nestjs/cli
nest new my-project
cd my-project
npm run start:dev
```

---

### Q4. What is a Module in NestJS?

**Answer:** A module is a class annotated with `@Module()` that groups related controllers, providers, and imports/exports. Every NestJS app has at least one root module (`AppModule`).

```typescript
import { Module } from '@nestjs/common';
import { CatsController } from './cats.controller';
import { CatsService } from './cats.service';

@Module({
  imports: [],
  controllers: [CatsController],
  providers: [CatsService],
  exports: [CatsService],
})
export class CatsModule {}
```

---

### Q5. What is a Controller in NestJS?

**Answer:** Controllers handle incoming HTTP requests and return responses. They use decorators like `@Get()`, `@Post()`, `@Param()`, `@Body()`.

```typescript
import { Controller, Get, Post, Body, Param } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  constructor(private readonly catsService: CatsService) {}

  @Get()
  findAll() {
    return this.catsService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.catsService.findOne(+id);
  }

  @Post()
  create(@Body() createCatDto: CreateCatDto) {
    return this.catsService.create(createCatDto);
  }
}
```

---

### Q6. What is a Provider/Service in NestJS?

**Answer:** Providers are classes that can be injected as dependencies. Services contain business logic and are decorated with `@Injectable()`.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class CatsService {
  private cats: Cat[] = [];

  findAll(): Cat[] {
    return this.cats;
  }

  findOne(id: number): Cat {
    return this.cats.find(cat => cat.id === id);
  }

  create(dto: CreateCatDto): Cat {
    const cat = { id: Date.now(), ...dto };
    this.cats.push(cat);
    return cat;
  }
}
```

---

### Q7. What is Dependency Injection in NestJS?

**Answer:** DI is a design pattern where NestJS automatically resolves and injects dependencies into classes via constructor injection, managed by the IoC (Inversion of Control) container.

```typescript
@Injectable()
export class CatsService {
  constructor(
    private readonly databaseService: DatabaseService, // auto-injected
  ) {}
}
```

---

### Q8. What is `@Injectable()` decorator?

**Answer:** Marks a class as a provider that can be managed and injected by NestJS's DI container.

```typescript
@Injectable()
export class EmailService {
  sendEmail(to: string, subject: string) {
    console.log(`Sending email to ${to}: ${subject}`);
  }
}
```

---

### Q9. What is the `@Module()` decorator?

**Answer:** Defines a NestJS module. Its metadata includes `imports`, `controllers`, `providers`, and `exports`.

```typescript
@Module({
  imports: [DatabaseModule],
  controllers: [AppController],
  providers: [AppService],
  exports: [AppService],
})
export class AppModule {}
```

---

### Q10. What is `main.ts` in NestJS?

**Answer:** The entry point that bootstraps the application using `NestFactory.create()`.

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('api');
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

---

### Q11. What HTTP methods does NestJS support?

**Answer:** `@Get()`, `@Post()`, `@Put()`, `@Patch()`, `@Delete()`, `@Options()`, `@Head()`, `@All()`.

```typescript
@Controller('users')
export class UsersController {
  @Get()       findAll() {}
  @Post()      create() {}
  @Put(':id')  replace() {}
  @Patch(':id') update() {}
  @Delete(':id') remove() {}
}
```

---

### Q12. How do you extract route parameters?

**Answer:** Use `@Param()` decorator.

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  return `User ID: ${id}`;
}

// Multiple params
@Get(':userId/posts/:postId')
getPost(@Param() params: { userId: string; postId: string }) {
  return params;
}
```

---

### Q13. How do you extract query parameters?

**Answer:** Use `@Query()` decorator.

```typescript
@Get()
findAll(
  @Query('page') page: number = 1,
  @Query('limit') limit: number = 10,
) {
  return { page, limit };
}

// Entire query object
@Get('search')
search(@Query() query: SearchDto) {
  return this.service.search(query);
}
```

---

### Q14. How do you extract request body?

**Answer:** Use `@Body()` decorator.

```typescript
@Post()
create(@Body() createUserDto: CreateUserDto) {
  return this.usersService.create(createUserDto);
}

// Specific property
@Post('partial')
update(@Body('email') email: string) {
  return { email };
}
```

---

### Q15. How do you extract request headers?

**Answer:** Use `@Headers()` decorator.

```typescript
@Get()
findAll(@Headers('authorization') auth: string) {
  return { auth };
}

@Get('all-headers')
getHeaders(@Headers() headers: Record<string, string>) {
  return headers;
}
```

---

### Q16. What is `@Req()` and `@Res()`?

**Answer:** Inject the raw Express/Fastify request and response objects. Avoid `@Res()` when possible — it disables NestJS response handling.

```typescript
@Get()
findAll(@Req() req: Request) {
  console.log(req.url);
  return this.service.findAll();
}

// Avoid unless necessary
@Get('raw')
raw(@Res() res: Response) {
  res.status(200).json({ message: 'Hello' });
}
```

---

### Q17. What is the NestJS CLI?

**Answer:** A command-line tool for scaffolding, generating, and managing NestJS projects.

```bash
nest generate module users
nest generate controller users
nest generate service users
nest g resource products   # full CRUD resource
```

---

### Q18. What is `nest g resource`?

**Answer:** Generates a complete CRUD module with controller, service, DTOs, and entity.

```bash
nest g resource users --no-spec
# Choose: REST API, GraphQL, Microservice, or WebSockets
```

---

### Q19. What is the difference between Express and NestJS?

**Answer:** Express is a minimal web framework; NestJS is an opinionated framework built on Express/Fastify with TypeScript, DI, modular architecture, and built-in support for guards, pipes, interceptors, and more.

```typescript
// Express
app.get('/users', (req, res) => res.json(users));

// NestJS
@Get('users')
findAll() { return this.usersService.findAll(); }
```

---

### Q20. Can NestJS use Fastify instead of Express?

**Answer:** Yes. Pass `NestFastifyApplication` to `NestFactory.create()`.

```typescript
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';

async function bootstrap() {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule,
    new FastifyAdapter(),
  );
  await app.listen(3000);
}
```

---

### Q21. What is a DTO (Data Transfer Object)?

**Answer:** A class defining the shape of data transferred between client and server, often used with validation.

```typescript
export class CreateUserDto {
  name: string;
  email: string;
  password: string;
}
```

---

### Q22. What is an Entity in NestJS?

**Answer:** A class representing a database table/model, typically used with TypeORM or Mongoose.

```typescript
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;
}
```

---

### Q23. What is `@nestjs/common`?

**Answer:** The core NestJS package containing essential decorators, interfaces, and utilities like `@Module`, `@Controller`, `@Injectable`, pipes, guards, and exception classes.

```typescript
import {
  Module, Controller, Injectable, Get, Post, Body,
  Param, Query, HttpException, HttpStatus,
} from '@nestjs/common';
```

---

### Q24. How do you set a global route prefix?

**Answer:** Use `app.setGlobalPrefix()` in `main.ts`.

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('api/v1');
  await app.listen(3000);
}
// Routes become: /api/v1/users
```

---

### Q25. What is `@Controller()` route prefix?

**Answer:** The string passed to `@Controller()` becomes the base path for all routes in that controller.

```typescript
@Controller('users')  // base: /users
export class UsersController {
  @Get('profile')     // /users/profile
  getProfile() {}
}
```

---

### Q26. How do you handle HTTP status codes?

**Answer:** Use `@HttpCode()` decorator or `@Res()` with status, or throw exceptions.

```typescript
@Post()
@HttpCode(201)
create(@Body() dto: CreateDto) {
  return this.service.create(dto);
}

@Delete(':id')
@HttpCode(204)
remove(@Param('id') id: string) {
  this.service.remove(id);
}
```

---

### Q27. What is `@Header()` decorator?

**Answer:** Sets custom response headers on a route handler.

```typescript
@Get()
@Header('Cache-Control', 'no-cache')
findAll() {
  return this.service.findAll();
}
```

---

### Q28. What is `@Redirect()` decorator?

**Answer:** Redirects the response to a given URL.

```typescript
@Get('docs')
@Redirect('https://docs.nestjs.com', 302)
getDocs() {}
```

---

### Q29. What is `@Render()` decorator?

**Answer:** Renders a server-side template (requires template engine setup).

```typescript
@Get()
@Render('index')
root() {
  return { message: 'Hello World' };
}
```

---

### Q30. How do you return custom response objects?

**Answer:** Return plain objects — NestJS serializes them to JSON automatically.

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  return {
    success: true,
    data: this.service.findOne(id),
    timestamp: new Date().toISOString(),
  };
}
```

---

### Q31. What is the `@nestjs/core` package?

**Answer:** Contains core NestJS functionality including `NestFactory`, `Reflector`, `ExecutionContext`, and module utilities.

```typescript
import { NestFactory, Reflector } from '@nestjs/core';
```

---

### Q32. What is a Feature Module?

**Answer:** A module that encapsulates a specific feature/domain (e.g., UsersModule, OrdersModule).

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

---

### Q33. What is a Shared Module?

**Answer:** A module that exports commonly used providers across multiple feature modules.

```typescript
@Module({
  providers: [DatabaseService, LoggerService],
  exports: [DatabaseService, LoggerService],
})
export class SharedModule {}
```

---

### Q34. What is a Global Module?

**Answer:** A module available everywhere without importing, using `@Global()` decorator.

```typescript
import { Global, Module } from '@nestjs/common';

@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

---

### Q35. What is the Root Module (`AppModule`)?

**Answer:** The top-level module that bootstraps the application and imports all feature modules.

```typescript
@Module({
  imports: [
    ConfigModule.forRoot(),
    UsersModule,
    AuthModule,
    DatabaseModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

---

### Q36. What is `imports` in `@Module()`?

**Answer:** Lists modules whose exported providers are needed by the current module.

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([User]), AuthModule],
  // ...
})
export class UsersModule {}
```

---

### Q37. What is `exports` in `@Module()`?

**Answer:** Makes providers from this module available to modules that import it.

```typescript
@Module({
  providers: [UsersService],
  exports: [UsersService], // other modules can inject UsersService
})
export class UsersModule {}
```

---

### Q38. What is `providers` in `@Module()`?

**Answer:** Registers injectable classes (services, repositories, factories) with the DI container.

```typescript
@Module({
  providers: [
    UsersService,
    { provide: 'CONFIG', useValue: { apiKey: 'abc' } },
  ],
})
export class UsersModule {}
```

---

### Q39. What is `controllers` in `@Module()`?

**Answer:** Registers controllers that handle HTTP routes for this module.

```typescript
@Module({
  controllers: [UsersController, UsersAdminController],
})
export class UsersModule {}
```

---

### Q40. How do you register a custom provider?

**Answer:** Use object syntax with `provide`, `useClass`, `useValue`, or `useFactory`.

```typescript
// useClass
{ provide: CatsService, useClass: MockCatsService }

// useValue
{ provide: 'API_KEY', useValue: 'my-secret-key' }

// useFactory
{
  provide: 'CONNECTION',
  useFactory: (config: ConfigService) => createConnection(config.get('DB_URL')),
  inject: [ConfigService],
}
```

---

### Q41. What is `useClass` provider?

**Answer:** Injects an instance of a specified class.

```typescript
const configServiceProvider = {
  provide: ConfigService,
  useClass: process.env.NODE_ENV === 'development'
    ? DevConfigService
    : ProdConfigService,
};
```

---

### Q42. What is `useValue` provider?

**Answer:** Injects a static value (string, object, array).

```typescript
const redisProvider = {
  provide: 'REDIS_CLIENT',
  useValue: new Redis({ host: 'localhost', port: 6379 }),
};
```

---

### Q43. What is `useFactory` provider?

**Answer:** Creates a provider dynamically using a factory function.

```typescript
{
  provide: 'DATABASE_CONNECTION',
  useFactory: async (configService: ConfigService) => {
    const url = configService.get('DATABASE_URL');
    return await createConnection(url);
  },
  inject: [ConfigService],
}
```

---

### Q44. What is `useExisting` provider?

**Answer:** Creates an alias to an existing provider token.

```typescript
{
  provide: 'AliasedLoggerService',
  useExisting: LoggerService,
}
```

---

### Q45. What are custom provider tokens?

**Answer:** Non-class tokens (strings or symbols) used to identify providers.

```typescript
export const ROLES_KEY = 'roles';

@Module({
  providers: [
    { provide: ROLES_KEY, useValue: ['admin', 'user'] },
  ],
})
export class AppModule {}
```

---

### Q46. What is Scope in NestJS providers?

**Answer:** Defines the lifecycle of a provider instance: `DEFAULT` (singleton), `REQUEST` (per request), or `TRANSIENT` (new instance every injection).

```typescript
@Injectable({ scope: Scope.REQUEST })
export class RequestScopedService {
  constructor(@Inject(REQUEST) private request: Request) {}
}
```

---

### Q47. What is a Singleton provider?

**Answer:** Default scope — one instance shared across the entire application.

```typescript
@Injectable() // scope: Scope.DEFAULT (singleton)
export class AppService {
  private counter = 0;
  increment() { return ++this.counter; }
}
```

---

### Q48. What is a Request-scoped provider?

**Answer:** A new instance is created for each incoming request.

```typescript
import { Injectable, Scope, Inject } from '@nestjs/common';
import { REQUEST } from '@nestjs/core';

@Injectable({ scope: Scope.REQUEST })
export class RequestService {
  constructor(@Inject(REQUEST) private readonly req: Request) {}
}
```

---

### Q49. What is a Transient-scoped provider?

**Answer:** A new instance is created every time it's injected.

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class TransientService {}
```

---

### Q50. How do you inject providers using `@Inject()`?

**Answer:** Use when injecting non-class tokens or optional dependencies.

```typescript
constructor(
  @Inject('CONFIG') private config: AppConfig,
  @Inject(CACHE_MANAGER) private cacheManager: Cache,
  @Optional() @Inject('OPTIONAL') private optional?: string,
) {}
```

---

### Q51. What is `@Optional()` decorator?

**Answer:** Makes a dependency optional — NestJS won't throw if the provider is missing.

```typescript
constructor(@Optional() @Inject('LOGGER') private logger?: Logger) {
  this.logger?.log('Service initialized');
}
```

---

### Q52. What is circular dependency and how to resolve it?

**Answer:** When Module A depends on B and B depends on A. Resolve using `forwardRef()`.

```typescript
// users.service.ts
@Injectable()
export class UsersService {
  constructor(
    @Inject(forwardRef(() => AuthService))
    private authService: AuthService,
  ) {}
}

// auth.service.ts
@Injectable()
export class AuthService {
  constructor(
    @Inject(forwardRef(() => UsersService))
    private usersService: UsersService,
  ) {}
}
```

---

### Q53. What is `ModuleRef`?

**Answer:** Provides access to the internal DI container to dynamically retrieve providers.

```typescript
@Injectable()
export class CatsService {
  constructor(private moduleRef: ModuleRef) {}

  async onModuleInit() {
    const dogsService = this.moduleRef.get(DogsService, { strict: false });
  }
}
```

---

### Q54. What is lifecycle hook `onModuleInit`?

**Answer:** Called once the module's dependencies are resolved.

```typescript
@Injectable()
export class UsersService implements OnModuleInit {
  onModuleInit() {
    console.log('UsersService initialized');
  }
}
```

---

### Q55. What is lifecycle hook `onApplicationBootstrap`?

**Answer:** Called after all modules are initialized but before app starts listening.

```typescript
@Injectable()
export class AppService implements OnApplicationBootstrap {
  onApplicationBootstrap() {
    console.log('Application is ready');
  }
}
```

---

### Q56. What is lifecycle hook `onModuleDestroy`?

**Answer:** Called before the module is destroyed (app shutdown).

```typescript
@Injectable()
export class DatabaseService implements OnModuleDestroy {
  onModuleDestroy() {
    this.connection.close();
  }
}
```

---

### Q57. What is lifecycle hook `beforeApplicationShutdown`?

**Answer:** Called when app receives shutdown signal (SIGTERM).

```typescript
@Injectable()
export class QueueService implements BeforeApplicationShutdown {
  beforeApplicationShutdown(signal: string) {
    console.log(`Shutting down due to ${signal}`);
  }
}
```

---

### Q58. What is lifecycle hook `onApplicationShutdown`?

**Answer:** Called after all connections are closed during shutdown.

```typescript
@Injectable()
export class LoggerService implements OnApplicationShutdown {
  onApplicationShutdown() {
    this.flushLogs();
  }
}
```

---

### Q59. What lifecycle hooks are available?

**Answer:** `OnModuleInit`, `OnApplicationBootstrap`, `OnModuleDestroy`, `BeforeApplicationShutdown`, `OnApplicationShutdown`.

```typescript
export class AppService implements
  OnModuleInit,
  OnApplicationBootstrap,
  OnModuleDestroy,
  BeforeApplicationShutdown,
  OnApplicationShutdown {
  onModuleInit() {}
  onApplicationBootstrap() {}
  onModuleDestroy() {}
  beforeApplicationShutdown(signal: string) {}
  onApplicationShutdown(signal?: string) {}
}
```

---

### Q60. What is `@nestjs/platform-express`?

**Answer:** The default HTTP platform adapter that integrates NestJS with Express.

```typescript
import { NestFactory } from '@nestjs/core';
import { NestExpressApplication } from '@nestjs/platform-express';

const app = await NestFactory.create<NestExpressApplication>(AppModule);
app.useStaticAssets(join(__dirname, '..', 'public'));
```

---

### Q61. How do you enable CORS in NestJS?

**Answer:** Call `app.enableCors()` in `main.ts`.

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.enableCors({
    origin: 'http://localhost:4200',
    methods: 'GET,HEAD,PUT,PATCH,POST,DELETE',
    credentials: true,
  });
  await app.listen(3000);
}
```

---

### Q62. How do you enable versioning in NestJS?

**Answer:** Use `app.enableVersioning()`.

```typescript
import { VersioningType } from '@nestjs/common';

app.enableVersioning({
  type: VersioningType.URI, // /v1/users, /v2/users
});

@Controller('users')
export class UsersController {
  @Version('1')
  @Get()
  findAllV1() {}

  @Version('2')
  @Get()
  findAllV2() {}
}
```

---

### Q63. What versioning types does NestJS support?

**Answer:** URI, Header, Media Type, and Custom.

```typescript
// Header versioning
app.enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' });

// Media type
app.enableVersioning({ type: VersioningType.MEDIA_TYPE, key: 'v=' });
```

---

### Q64. What is `@Ip()` decorator?

**Answer:** Extracts the client's IP address from the request.

```typescript
@Get()
findAll(@Ip() ip: string) {
  console.log(`Request from IP: ${ip}`);
}
```

---

### Q65. What is `@HostParam()` decorator?

**Answer:** Extracts host parameters from subdomain routes.

```typescript
@Controller({ host: ':account.example.com' })
export class AccountController {
  @Get()
  getInfo(@HostParam('account') account: string) {
    return { account };
  }
}
```

---

### Q66. What is `@Session()` decorator?

**Answer:** Extracts session data (requires session middleware).

```typescript
@Get('profile')
getProfile(@Session() session: Record<string, any>) {
  return session.user;
}
```

---

### Q67. What is `@Next()` decorator?

**Answer:** Used in middleware to pass control to the next middleware.

```typescript
export function logger(req: Request, res: Response, next: NextFunction) {
  console.log(`Request: ${req.method} ${req.url}`);
  next();
}
```

---

### Q68. How do you create a sub-route controller?

**Answer:** NestJS doesn't have nested controllers — use route prefixes or separate controllers.

```typescript
@Controller('users')
export class UsersController {}

@Controller('users/:userId/posts')
export class UserPostsController {
  @Get()
  findAll(@Param('userId') userId: string) {}
}
```

---

### Q69. What is `@Sse()` for Server-Sent Events?

**Answer:** Creates an SSE endpoint that streams events to the client.

```typescript
import { Sse, MessageEvent } from '@nestjs/common';
import { Observable, interval, map } from 'rxjs';

@Sse('events')
sendEvents(): Observable<MessageEvent> {
  return interval(1000).pipe(
    map((num) => ({ data: { count: num } })),
  );
}
```

---

### Q70. What is `@nestjs/schedule`?

**Answer:** Provides cron jobs and interval-based task scheduling.

```typescript
import { Cron, CronExpression } from '@nestjs/schedule';

@Injectable()
export class TasksService {
  @Cron(CronExpression.EVERY_30_SECONDS)
  handleCron() {
    console.log('Running every 30 seconds');
  }
}
```

---

### Q71. How do you register a cron job module?

**Answer:** Import `ScheduleModule.forRoot()` in AppModule.

```typescript
import { ScheduleModule } from '@nestjs/schedule';

@Module({
  imports: [ScheduleModule.forRoot()],
  providers: [TasksService],
})
export class AppModule {}
```

---

### Q72. What is `@Interval()` decorator?

**Answer:** Runs a method at a fixed interval in milliseconds.

```typescript
@Interval(5000)
handleInterval() {
  console.log('Called every 5 seconds');
}
```

---

### Q73. What is `@Timeout()` decorator?

**Answer:** Runs a method once after a specified delay.

```typescript
@Timeout(3000)
handleTimeout() {
  console.log('Called once after 3 seconds');
}
```

---

### Q74. What is `@nestjs/event-emitter`?

**Answer:** Implements an event-driven architecture using the observer pattern.

```typescript
// Emit
this.eventEmitter.emit('order.created', { orderId: 1 });

// Listen
@OnEvent('order.created')
handleOrderCreated(payload: { orderId: number }) {
  console.log(`Order ${payload.orderId} created`);
}
```

---

### Q75. How do you set up EventEmitter?

**Answer:** Import `EventEmitterModule.forRoot()`.

```typescript
import { EventEmitterModule } from '@nestjs/event-emitter';

@Module({
  imports: [EventEmitterModule.forRoot()],
})
export class AppModule {}
```

---

### Q76. What is `@nestjs/config`?

**Answer:** Manages environment variables and configuration files.

```typescript
import { ConfigModule, ConfigService } from '@nestjs/config';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })],
})
export class AppModule {}

@Injectable()
export class AppService {
  constructor(private config: ConfigService) {
    const dbHost = this.config.get<string>('DATABASE_HOST');
  }
}
```

---

### Q77. How do you use `.env` files with ConfigModule?

**Answer:** `ConfigModule.forRoot()` loads `.env` automatically.

```typescript
// .env
DATABASE_HOST=localhost
DATABASE_PORT=5432

// usage
const host = this.configService.get('DATABASE_HOST');
const port = this.configService.get<number>('DATABASE_PORT');
```

---

### Q78. What is configuration namespacing?

**Answer:** Organize config into namespaced objects using `registerAs()`.

```typescript
// config/database.config.ts
export default registerAs('database', () => ({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT, 10) || 5432,
}));

// usage
const dbHost = this.configService.get('database.host');
```

---

### Q79. How do you validate environment variables?

**Answer:** Use Joi or class-validator with `ConfigModule.forRoot({ validationSchema })`.

```typescript
import * as Joi from 'joi';

ConfigModule.forRoot({
  validationSchema: Joi.object({
    NODE_ENV: Joi.string().valid('development', 'production').required(),
    PORT: Joi.number().default(3000),
    DATABASE_URL: Joi.string().required(),
  }),
});
```

---

### Q80. What is `@nestjs/swagger`?

**Answer:** Generates OpenAPI (Swagger) documentation automatically from decorators.

```typescript
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

const config = new DocumentBuilder()
  .setTitle('My API')
  .setVersion('1.0')
  .addBearerAuth()
  .build();
const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api/docs', app, document);
```

---

### Q81. How do you document DTOs with Swagger?

**Answer:** Use `@ApiProperty()` decorator.

```typescript
import { ApiProperty } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'John Doe', description: 'User full name' })
  name: string;

  @ApiProperty({ example: 'john@example.com' })
  email: string;
}
```

---

### Q82. How do you document controller endpoints?

**Answer:** Use `@ApiTags()`, `@ApiOperation()`, `@ApiResponse()`.

```typescript
@ApiTags('users')
@Controller('users')
export class UsersController {
  @ApiOperation({ summary: 'Get all users' })
  @ApiResponse({ status: 200, description: 'List of users', type: [User] })
  @Get()
  findAll() {}
}
```

---

### Q83. What is `@ApiBearerAuth()`?

**Answer:** Marks an endpoint as requiring Bearer token authentication in Swagger.

```typescript
@ApiBearerAuth()
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile() {}
```

---

### Q84. What is `@ApiParam()` and `@ApiQuery()`?

**Answer:** Document route parameters and query strings in Swagger.

```typescript
@Get(':id')
@ApiParam({ name: 'id', type: 'number' })
@ApiQuery({ name: 'include', required: false })
findOne(@Param('id') id: number) {}
```

---

### Q85. What is `@ApiBody()`?

**Answer:** Documents the request body schema in Swagger.

```typescript
@Post()
@ApiBody({ type: CreateUserDto })
create(@Body() dto: CreateUserDto) {}
```

---

### Q86. What is `@ApiExcludeEndpoint()`?

**Answer:** Excludes an endpoint from Swagger documentation.

```typescript
@ApiExcludeEndpoint()
@Get('internal')
internalRoute() {}
```

---

### Q87. What is `@ApiHideProperty()`?

**Answer:** Hides a DTO property from Swagger schema.

```typescript
export class UserDto {
  @ApiProperty()
  name: string;

  @ApiHideProperty()
  password: string;
}
```

---

### Q88. How do you serve static files?

**Answer:** Use `ServeStaticModule` or Express static middleware.

```typescript
import { ServeStaticModule } from '@nestjs/serve-static';

@Module({
  imports: [
    ServeStaticModule.forRoot({
      rootPath: join(__dirname, '..', 'public'),
    }),
  ],
})
export class AppModule {}
```

---

### Q89. What is `@nestjs/serve-static`?

**Answer:** Module for serving static assets like HTML, CSS, JS, images.

```typescript
ServeStaticModule.forRoot({
  rootPath: join(__dirname, '..', 'client'),
  exclude: ['/api*'],
})
```

---

### Q90. How do you handle file uploads?

**Answer:** Use `@UseInterceptors(FileInterceptor())` with Multer.

```typescript
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  return { filename: file.originalname, size: file.size };
}
```

---

### Q91. How do you upload multiple files?

**Answer:** Use `FilesInterceptor()` or `FileFieldsInterceptor()`.

```typescript
@Post('upload-multiple')
@UseInterceptors(FilesInterceptor('files', 10))
uploadFiles(@UploadedFiles() files: Express.Multer.File[]) {
  return files.map(f => f.originalname);
}
```

---

### Q92. What is `@UploadedFile()` vs `@UploadedFiles()`?

**Answer:** `@UploadedFile()` for single file; `@UploadedFiles()` for multiple files.

```typescript
@UseInterceptors(FileInterceptor('avatar'))
uploadAvatar(@UploadedFile() file: Express.Multer.File) {}

@UseInterceptors(FilesInterceptor('photos', 5))
uploadPhotos(@UploadedFiles() files: Express.Multer.File[]) {}
```

---

### Q93. How do you validate uploaded files?

**Answer:** Use `ParseFilePipe` with validators.

```typescript
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
upload(
  @UploadedFile(
    new ParseFilePipe({
      validators: [
        new MaxFileSizeValidator({ maxSize: 1024 * 1024 }), // 1MB
        new FileTypeValidator({ fileType: 'image/jpeg' }),
      ],
    }),
  )
  file: Express.Multer.File,
) {}
```

---

### Q94. What is `@nestjs/throttler`?

**Answer:** Rate limiting module to prevent abuse.

```typescript
import { ThrottlerModule, ThrottlerGuard } from '@nestjs/throttler';

@Module({
  imports: [ThrottlerModule.forRoot([{ ttl: 60000, limit: 10 }])],
  providers: [{ provide: APP_GUARD, useClass: ThrottlerGuard }],
})
export class AppModule {}
```

---

### Q95. How do you skip rate limiting on a route?

**Answer:** Use `@SkipThrottle()` decorator.

```typescript
@SkipThrottle()
@Get('health')
healthCheck() {
  return { status: 'ok' };
}
```

---

### Q96. What is `@nestjs/terminus`?

**Answer:** Health check module for monitoring application health.

```typescript
@Controller('health')
export class HealthController {
  constructor(private health: HealthCheckService) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
    ]);
  }
}
```

---

### Q97. What is `@HealthCheck()` decorator?

**Answer:** Marks an endpoint as a health check endpoint.

```typescript
@Get()
@HealthCheck()
check() {
  return this.health.check([
    () => this.http.pingCheck('google', 'https://google.com'),
    () => this.disk.checkStorage('disk', { thresholdPercent: 0.9 }),
  ]);
}
```

---

### Q98. What is `@nestjs/axios` HttpModule?

**Answer:** Wraps Axios for making HTTP requests from NestJS services.

```typescript
import { HttpModule, HttpService } from '@nestjs/axios';

@Injectable()
export class ApiService {
  constructor(private http: HttpService) {}

  fetchUsers() {
    return this.http.get('https://api.example.com/users').pipe(
      map(response => response.data),
    );
  }
}
```

---

### Q99. What is RxJS role in NestJS?

**Answer:** NestJS uses RxJS Observables for interceptors, microservices, and HTTP responses.

```typescript
@Get()
findAll(): Observable<User[]> {
  return from(this.usersService.findAll());
}

@UseInterceptors(TimeoutInterceptor)
@Get('slow')
slowEndpoint() {}
```

---

### Q100. What is the difference between Promise and Observable in NestJS?

**Answer:** Both work as return types. Observables support streaming, operators, and cancellation; Promises resolve once.

```typescript
// Promise
@Get()
async findAll(): Promise<User[]> {
  return this.service.findAll();
}

// Observable
@Get()
findAll(): Observable<User[]> {
  return from(this.service.findAll());
}
```

---

## Part 2: Core Building Blocks

### Q101. What is a Pipe in NestJS?

**Answer:** Pipes transform input data or validate it before it reaches the route handler.

```typescript
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.usersService.findOne(id);
}
```

---

### Q102. What built-in pipes does NestJS provide?

**Answer:** `ValidationPipe`, `ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseUUIDPipe`, `ParseArrayPipe`, `ParseEnumPipe`, `DefaultValuePipe`, `ParseFilePipe`.

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
  @Query('active', ParseBoolPipe) active: boolean,
) {}
```

---

### Q103. What is `ValidationPipe`?

**Answer:** Validates incoming data against DTO class-validator decorators and transforms plain objects to class instances.

```typescript
// main.ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
  transform: true,
}));
```

---

### Q104. What is `ParseIntPipe`?

**Answer:** Parses a string parameter to an integer; throws 400 if invalid.

```typescript
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  // id is guaranteed to be a number
}
```

---

### Q105. What is `ParseUUIDPipe`?

**Answer:** Validates that a parameter is a valid UUID.

```typescript
@Get(':id')
findOne(@Param('id', ParseUUIDPipe) id: string) {}
```

---

### Q106. What is `ParseEnumPipe`?

**Answer:** Validates that a value belongs to a specified enum.

```typescript
enum Status { ACTIVE = 'active', INACTIVE = 'inactive' }

@Get()
findByStatus(@Query('status', new ParseEnumPipe(Status)) status: Status) {}
```

---

### Q107. What is `DefaultValuePipe`?

**Answer:** Provides a default value when the input is undefined.

```typescript
@Get()
findAll(@Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number) {}
```

---

### Q108. How do you create a custom pipe?

**Answer:** Implement `PipeTransform` interface.

```typescript
@Injectable()
export class TrimPipe implements PipeTransform {
  transform(value: string) {
    return typeof value === 'string' ? value.trim() : value;
  }
}

@Get()
search(@Query('q', TrimPipe) query: string) {}
```

---

### Q109. What is `PipeTransform` interface?

**Answer:** Requires implementing `transform(value, metadata)` method.

```typescript
import { PipeTransform, ArgumentMetadata } from '@nestjs/common';

@Injectable()
export class UppercasePipe implements PipeTransform<string, string> {
  transform(value: string, metadata: ArgumentMetadata): string {
    return value.toUpperCase();
  }
}
```

---

### Q110. How do you apply pipes globally?

**Answer:** Register with `app.useGlobalPipes()` or `APP_PIPE` provider.

```typescript
// main.ts
app.useGlobalPipes(new ValidationPipe());

// or in module
{ provide: APP_PIPE, useClass: ValidationPipe }
```

---

### Q111. How do you apply pipes at controller level?

**Answer:** Use `@UsePipes()` on the controller class.

```typescript
@UsePipes(new ValidationPipe())
@Controller('users')
export class UsersController {}
```

---

### Q112. How do you apply pipes at method level?

**Answer:** Use `@UsePipes()` on individual route handlers.

```typescript
@Post()
@UsePipes(new ValidationPipe({ transform: true }))
create(@Body() dto: CreateUserDto) {}
```

---

### Q113. What is `ValidationPipe` whitelist option?

**Answer:** Strips properties not defined in the DTO.

```typescript
new ValidationPipe({ whitelist: true })
// { name: 'John', hacker: 'field' } → { name: 'John' }
```

---

### Q114. What is `ValidationPipe` forbidNonWhitelisted?

**Answer:** Throws an error if unknown properties are sent.

```typescript
new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true, // throws 400 for extra fields
})
```

---

### Q115. What is `ValidationPipe` transform option?

**Answer:** Automatically transforms payloads to DTO class instances and converts types.

```typescript
new ValidationPipe({ transform: true })
// query param "1" → number 1 when DTO uses @Type(() => Number)
```

---

### Q116. What is a Guard in NestJS?

**Answer:** Guards determine whether a request should be handled based on conditions like authentication/authorization. They run after middleware, before interceptors and pipes.

```typescript
@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return !!request.user;
  }
}
```

---

### Q117. What is `CanActivate` interface?

**Answer:** Guards must implement `canActivate()` returning boolean, Promise, or Observable.

```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.get<string[]>('roles', context.getHandler());
    const request = context.switchToHttp().getRequest();
    return roles.some(role => request.user.roles.includes(role));
  }
}
```

---

### Q118. How do you apply guards?

**Answer:** Use `@UseGuards()` at method, controller, or global level.

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Get('admin')
adminRoute() {}

// Global
{ provide: APP_GUARD, useClass: JwtAuthGuard }
```

---

### Q119. What is `ExecutionContext`?

**Answer:** Provides access to the request context, handler, and class — works across HTTP, WebSockets, and RPC.

```typescript
canActivate(context: ExecutionContext): boolean {
  const ctx = context.switchToHttp();
  const request = ctx.getRequest<Request>();
  const handler = context.getHandler();
  const classRef = context.getClass();
}
```

---

### Q120. What is `Reflector` in guards?

**Answer:** Utility to read metadata set by custom decorators.

```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!roles) return true;
    const { user } = context.switchToHttp().getRequest();
    return roles.some(role => user.roles?.includes(role));
  }
}
```

---

### Q121. What is `@SetMetadata()`?

**Answer:** Attaches custom metadata to route handlers or controllers.

```typescript
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Roles('admin')
@Get('admin')
adminOnly() {}
```

---

### Q122. What is a custom `@Roles()` decorator?

**Answer:** A convenience wrapper around `SetMetadata`.

```typescript
import { SetMetadata } from '@nestjs/common';
export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);

@Roles('admin', 'moderator')
@Delete(':id')
remove(@Param('id') id: string) {}
```

---

### Q123. What is `@Public()` decorator pattern?

**Answer:** Mark routes as public to skip authentication guards.

```typescript
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);

// In JwtAuthGuard
const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
  context.getHandler(),
  context.getClass(),
]);
if (isPublic) return true;
```

---

### Q124. What is an Interceptor in NestJS?

**Answer:** Interceptors wrap route handlers to add extra logic before/after execution — logging, caching, transforming responses.

```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const now = Date.now();
    return next.handle().pipe(
      tap(() => console.log(`Request took ${Date.now() - now}ms`)),
    );
  }
}
```

---

### Q125. What is `NestInterceptor` interface?

**Answer:** Requires implementing `intercept(context, next)` returning an Observable.

```typescript
@Injectable()
export class TransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    return next.handle().pipe(
      map(data => ({ success: true, data, timestamp: new Date() })),
    );
  }
}
```

---

### Q126. What is `CallHandler`?

**Answer:** Wraps the route handler execution; calling `next.handle()` invokes the handler.

```typescript
intercept(context: ExecutionContext, next: CallHandler) {
  console.log('Before handler');
  return next.handle().pipe(
    tap(() => console.log('After handler')),
  );
}
```

---

### Q127. How do you apply interceptors globally?

**Answer:** Use `app.useGlobalInterceptors()` or `APP_INTERCEPTOR`.

```typescript
app.useGlobalInterceptors(new LoggingInterceptor());

// or
{ provide: APP_INTERCEPTOR, useClass: LoggingInterceptor }
```

---

### Q128. What is a response transform interceptor?

**Answer:** Wraps all responses in a consistent format.

```typescript
@Injectable()
export class ResponseInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    return next.handle().pipe(
      map(data => ({
        statusCode: context.switchToHttp().getResponse().statusCode,
        data,
      })),
    );
  }
}
```

---

### Q129. What is a timeout interceptor?

**Answer:** Cancels requests that exceed a time limit.

```typescript
@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  constructor(private readonly timeoutMs: number = 5000) {}

  intercept(context: ExecutionContext, next: CallHandler) {
    return next.handle().pipe(
      timeout(this.timeoutMs),
      catchError(err =>
        err.name === 'TimeoutError'
          ? throwError(() => new RequestTimeoutException())
          : throwError(() => err),
      ),
    );
  }
}
```

---

### Q130. What is a cache interceptor?

**Answer:** Caches GET request responses using `@nestjs/cache-manager`.

```typescript
@Injectable()
export class HttpCacheInterceptor extends CacheInterceptor {
  trackBy(context: ExecutionContext): string | undefined {
    const request = context.switchToHttp().getRequest();
    return request.method === 'GET' ? request.url : undefined;
  }
}
```

---

### Q131. What is an Exception Filter in NestJS?

**Answer:** Catches exceptions and formats error responses.

```typescript
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const status = exception.getStatus();
    response.status(status).json({
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
    });
  }
}
```

---

### Q132. What is `@Catch()` decorator?

**Answer:** Specifies which exception types a filter handles.

```typescript
@Catch()                          // all exceptions
@Catch(HttpException)             // HTTP exceptions only
@Catch(NotFoundException, BadRequestException)  // specific types
```

---

### Q133. What is `ArgumentsHost`?

**Answer:** Provides access to the arguments passed to the handler — works across HTTP, WebSockets, RPC.

```typescript
catch(exception: unknown, host: ArgumentsHost) {
  const ctx = host.switchToHttp();
  const response = ctx.getResponse();
  const request = ctx.getRequest();
}
```

---

### Q134. How do you apply exception filters globally?

**Answer:** Use `app.useGlobalFilters()` or `APP_FILTER`.

```typescript
app.useGlobalFilters(new AllExceptionsFilter());

{ provide: APP_FILTER, useClass: AllExceptionsFilter }
```

---

### Q135. What is a global catch-all exception filter?

**Answer:** Catches all unhandled exceptions for consistent error responses.

```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;
    response.status(status).json({
      statusCode: status,
      message: exception instanceof Error ? exception.message : 'Internal error',
    });
  }
}
```

---

### Q136. What built-in HTTP exceptions exist?

**Answer:** `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `NotFoundException`, `ConflictException`, `InternalServerErrorException`, `NotImplementedException`, etc.

```typescript
throw new NotFoundException(`User #${id} not found`);
throw new BadRequestException('Invalid email format');
throw new UnauthorizedException('Invalid credentials');
```

---

### Q137. How do you throw custom HTTP exceptions?

**Answer:** Extend `HttpException` or use it directly with custom response.

```typescript
throw new HttpException({
  status: HttpStatus.FORBIDDEN,
  error: 'Insufficient permissions',
  code: 'AUTH_001',
}, HttpStatus.FORBIDDEN);
```

---

### Q138. What is Middleware in NestJS?

**Answer:** Functions executed before the route handler — logging, parsing, authentication checks.

```typescript
@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`${req.method} ${req.originalUrl}`);
    next();
  }
}
```

---

### Q139. How do you register middleware?

**Answer:** Implement `NestModule` and use `configure()` with `MiddlewareConsumer`.

```typescript
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .exclude('health')
      .forRoutes('*');
  }
}
```

---

### Q140. What is functional middleware?

**Answer:** A plain function instead of a class — simpler for basic tasks.

```typescript
export function logger(req: Request, res: Response, next: NextFunction) {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
  next();
}

consumer.apply(logger).forRoutes('*');
```

---

### Q141. How do you apply middleware to specific routes?

**Answer:** Use `forRoutes()` with controller class or route path.

```typescript
consumer
  .apply(AuthMiddleware)
  .forRoutes({ path: 'users', method: RequestMethod.GET });
```

---

### Q142. What is the request lifecycle order?

**Answer:** Middleware → Guards → Interceptors (before) → Pipes → Route Handler → Interceptors (after) → Exception Filters.

```
Incoming Request
  → Middleware
  → Guards
  → Interceptors (pre)
  → Pipes
  → Controller Handler
  → Interceptors (post)
  → Response
  (Exception Filters catch errors at any point)
```

---

### Q143. What is `class-validator`?

**Answer:** Library for decorator-based validation, used with ValidationPipe.

```typescript
import { IsEmail, IsString, MinLength, IsOptional } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @IsOptional()
  @IsString()
  bio?: string;
}
```

---

### Q144. What is `class-transformer`?

**Answer:** Transforms plain objects to class instances and vice versa.

```typescript
import { plainToInstance } from 'class-transformer';
import { validate } from 'class-validator';

const dto = plainToInstance(CreateUserDto, plainObject);
const errors = await validate(dto);
```

---

### Q145. What is `@Type()` decorator?

**Answer:** Specifies type transformation for nested objects and arrays.

```typescript
import { Type } from 'class-transformer';

export class CreateOrderDto {
  @Type(() => OrderItemDto)
  items: OrderItemDto[];

  @Type(() => Number)
  quantity: number;
}
```

---

### Q146. What is `@ValidateNested()`?

**Answer:** Validates nested objects/arrays when used with `@Type()`.

```typescript
export class CreateOrderDto {
  @ValidateNested({ each: true })
  @Type(() => OrderItemDto)
  items: OrderItemDto[];
}
```

---

### Q147. What is `@IsOptional()` validator?

**Answer:** Skips validation if the value is null or undefined.

```typescript
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  name?: string;
}
```

---

### Q148. What is `@Transform()` decorator?

**Answer:** Custom transformation during validation.

```typescript
export class QueryDto {
  @Transform(({ value }) => value.trim().toLowerCase())
  @IsEmail()
  email: string;

  @Transform(({ value }) => parseInt(value, 10))
  @IsNumber()
  page: number;
}
```

---

### Q149. What is partial DTO pattern?

**Answer:** Use `PartialType()` from `@nestjs/mapped-types` for update DTOs.

```typescript
import { PartialType } from '@nestjs/mapped-types';

export class UpdateUserDto extends PartialType(CreateUserDto) {}
// All fields from CreateUserDto become optional
```

---

### Q150. What is `@nestjs/mapped-types`?

**Answer:** Provides utility types: `PartialType`, `PickType`, `OmitType`, `IntersectionType`.

```typescript
export class UpdateCatDto extends PartialType(CreateCatDto) {}
export class PublicUserDto extends OmitType(UserDto, ['password'] as const) {}
export class CreateCatDto extends PickType(Cat, ['name', 'breed'] as const) {}
```

---

### Q151. What is `PickType()`?

**Answer:** Creates a DTO with only selected properties from a class.

```typescript
export class CreateUserDto extends PickType(User, ['email', 'password'] as const) {}
```

---

### Q152. What is `OmitType()`?

**Answer:** Creates a DTO excluding specified properties.

```typescript
export class PublicUserDto extends OmitType(User, ['password', 'refreshToken'] as const) {}
```

---

### Q153. What is `IntersectionType()`?

**Answer:** Combines multiple DTOs into one.

```typescript
export class CreateAdminDto extends IntersectionType(
  CreateUserDto,
  AdminPermissionsDto,
) {}
```

---

### Q154. What is `@ApiPropertyOptional()`?

**Answer:** Swagger decorator for optional properties.

```typescript
export class UpdateUserDto {
  @ApiPropertyOptional({ example: 'John' })
  @IsOptional()
  @IsString()
  name?: string;
}
```

---

### Q155. What is custom decorator creation?

**Answer:** Create reusable parameter or method decorators.

```typescript
// Parameter decorator
export const User = createParamDecorator(
  (data: string, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    const user = request.user;
    return data ? user?.[data] : user;
  },
);

@Get('profile')
getProfile(@User() user: UserEntity) {}

@Get('email')
getEmail(@User('email') email: string) {}
```

---

### Q156. What is `createParamDecorator()`?

**Answer:** Factory function to create custom parameter decorators.

```typescript
export const TenantId = createParamDecorator(
  (_data: unknown, ctx: ExecutionContext): string => {
    const request = ctx.switchToHttp().getRequest();
    return request.headers['x-tenant-id'];
  },
);
```

---

### Q157. What is `applyDecorators()`?

**Answer:** Combines multiple decorators into one.

```typescript
import { applyDecorators, UseGuards, SetMetadata } from '@nestjs/common';

export function Auth(...roles: string[]) {
  return applyDecorators(
    SetMetadata('roles', roles),
    UseGuards(JwtAuthGuard, RolesGuard),
  );
}

@Auth('admin')
@Get('dashboard')
dashboard() {}
```

---

### Q158. What is `@nestjs/passport`?

**Answer:** Passport.js integration for authentication strategies.

```typescript
import { PassportModule } from '@nestjs/passport';

@Module({
  imports: [PassportModule.register({ defaultStrategy: 'jwt' })],
  providers: [JwtStrategy, AuthService],
})
export class AuthModule {}
```

---

### Q159. What is a Passport Strategy?

**Answer:** Defines how authentication is performed (JWT, Local, OAuth, etc.).

```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: configService.get('JWT_SECRET'),
    });
  }

  async validate(payload: JwtPayload) {
    return { userId: payload.sub, email: payload.email };
  }
}
```

---

### Q160. What is `AuthGuard('jwt')`?

**Answer:** Activates a Passport strategy for a route.

```typescript
@UseGuards(AuthGuard('jwt'))
@Get('profile')
getProfile(@Request() req) {
  return req.user;
}
```

---

### Q161. What is Local Strategy for login?

**Answer:** Validates username/password credentials.

```typescript
@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private authService: AuthService) {
    super({ usernameField: 'email' });
  }

  async validate(email: string, password: string) {
    const user = await this.authService.validateUser(email, password);
    if (!user) throw new UnauthorizedException();
    return user;
  }
}
```

---

### Q162. What is `@UseGuards(AuthGuard('local'))`?

**Answer:** Protects login endpoint with local strategy.

```typescript
@UseGuards(AuthGuard('local'))
@Post('login')
login(@Request() req) {
  return this.authService.login(req.user);
}
```

---

### Q163. What is Dynamic Module?

**Answer:** A module configured at runtime with `forRoot()`, `forRootAsync()`, `register()`.

```typescript
@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        { provide: 'DATABASE_OPTIONS', useValue: options },
        DatabaseService,
      ],
      exports: [DatabaseService],
      global: options.isGlobal,
    };
  }
}
```

---

### Q164. What is `forRoot()` vs `register()`?

**Answer:** `forRoot()` typically configures once at app level (global config); `register()` for feature-level repeated registration.

```typescript
// App level - once
ConfigModule.forRoot()
TypeOrmModule.forRoot({ ... })

// Feature level - per module
TypeOrmModule.forFeature([User])
BullModule.registerQueue({ name: 'email' })
```

---

### Q165. What is `forRootAsync()`?

**Answer:** Async dynamic module configuration using factories.

```typescript
TypeOrmModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    host: config.get('DB_HOST'),
    port: config.get('DB_PORT'),
    username: config.get('DB_USER'),
    password: config.get('DB_PASS'),
    database: config.get('DB_NAME'),
    autoLoadEntities: true,
    synchronize: false,
  }),
  inject: [ConfigService],
})
```

---

### Q166. What is `@Global()` dynamic module?

**Answer:** Makes a dynamically registered module available globally.

```typescript
static forRoot(options: Options): DynamicModule {
  return {
    module: MyModule,
    global: true,
    providers: [...],
    exports: [...],
  };
}
```

---

### Q167. What is Lazy Loading Modules?

**Answer:** Load modules on demand using `LazyModuleLoader`.

```typescript
@Injectable()
export class CatsService {
  constructor(private lazyModuleLoader: LazyModuleLoader) {}

  async loadDogsModule() {
    const moduleRef = await this.lazyModuleLoader.load(() => DogsModule);
    const dogsService = moduleRef.get(DogsService);
    return dogsService.findAll();
  }
}
```

---

### Q168. What is `@nestjs/bull`?

**Answer:** Bull queue integration for background job processing.

```typescript
BullModule.forRoot({
  redis: { host: 'localhost', port: 6379 },
});

BullModule.registerQueue({ name: 'email' });

@Processor('email')
export class EmailProcessor {
  @Process('welcome')
  async sendWelcome(job: Job<{ email: string }>) {
    await this.emailService.send(job.data.email, 'Welcome!');
  }
}
```

---

### Q169. What is `@Process()` decorator?

**Answer:** Marks a method as a Bull queue job processor.

```typescript
@Processor('orders')
export class OrderProcessor {
  @Process('fulfill')
  async handleFulfill(job: Job) {
    await this.fulfillOrder(job.data.orderId);
  }

  @Process({ name: 'cancel', concurrency: 5 })
  async handleCancel(job: Job) {}
}
```

---

### Q170. What is `@InjectQueue()`?

**Answer:** Injects a Bull queue instance into a service.

```typescript
@Injectable()
export class EmailService {
  constructor(@InjectQueue('email') private emailQueue: Queue) {}

  async sendWelcome(email: string) {
    await this.emailQueue.add('welcome', { email }, {
      delay: 5000,
      attempts: 3,
    });
  }
}
```

---

### Q171. What is `@nestjs/cache-manager`?

**Answer:** Caching module supporting in-memory and Redis stores.

```typescript
CacheModule.register({ isGlobal: true, ttl: 5000 });

@Injectable()
export class UsersService {
  constructor(@Inject(CACHE_MANAGER) private cache: Cache) {}

  async findOne(id: number) {
    const cached = await this.cache.get(`user:${id}`);
    if (cached) return cached;
    const user = await this.repo.findOne(id);
    await this.cache.set(`user:${id}`, user, 60000);
    return user;
  }
}
```

---

### Q172. What is `@CacheKey()` and `@CacheTTL()`?

**Answer:** Customize cache key and TTL per route.

```typescript
@Get(':id')
@CacheKey('custom_key')
@CacheTTL(30000)
@UseInterceptors(CacheInterceptor)
findOne(@Param('id') id: string) {}
```

---

### Q173. What is `@nestjs/websockets`?

**Answer:** WebSocket support using Socket.IO or ws adapters.

```typescript
@WebSocketGateway({ cors: true })
export class EventsGateway {
  @WebSocketServer()
  server: Server;

  @SubscribeMessage('message')
  handleMessage(@MessageBody() data: string, @ConnectedSocket() client: Socket) {
    this.server.emit('message', { from: client.id, data });
  }
}
```

---

### Q174. What is `@WebSocketGateway()`?

**Answer:** Marks a class as a WebSocket gateway (controller for WS).

```typescript
@WebSocketGateway(3001, { namespace: 'events', cors: { origin: '*' } })
export class EventsGateway implements OnGatewayInit, OnGatewayConnection {
  afterInit() { console.log('Gateway initialized'); }
  handleConnection(client: Socket) { console.log(`Client connected: ${client.id}`); }
}
```

---

### Q175. What is `@SubscribeMessage()`?

**Answer:** Handles incoming WebSocket messages.

```typescript
@SubscribeMessage('joinRoom')
handleJoinRoom(
  @MessageBody() room: string,
  @ConnectedSocket() client: Socket,
) {
  client.join(room);
  return { event: 'joined', room };
}
```

---

### Q176. What is `@nestjs/graphql`?

**Answer:** GraphQL integration supporting code-first and schema-first approaches.

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,
  autoSchemaFile: join(process.cwd(), 'src/schema.gql'),
  sortSchema: true,
});
```

---

### Q177. What is code-first GraphQL?

**Answer:** Generate GraphQL schema from TypeScript decorators.

```typescript
@ObjectType()
export class User {
  @Field(() => ID)
  id: number;

  @Field()
  email: string;
}

@Resolver(() => User)
export class UsersResolver {
  @Query(() => [User])
  users() { return this.usersService.findAll(); }

  @Mutation(() => User)
  createUser(@Args('input') input: CreateUserInput) {
    return this.usersService.create(input);
  }
}
```

---

### Q178. What is `@Resolver()`?

**Answer:** GraphQL equivalent of a controller.

```typescript
@Resolver(() => Post)
export class PostsResolver {
  @ResolveField(() => User)
  author(@Parent() post: Post) {
    return this.usersService.findOne(post.authorId);
  }
}
```

---

### Q179. What is `@ResolveField()`?

**Answer:** Resolves nested/related fields in GraphQL.

```typescript
@ResolveField(() => [Comment])
comments(@Parent() post: Post) {
  return this.commentsService.findByPostId(post.id);
}
```

---

### Q180. What is GraphQL subscription?

**Answer:** Real-time data via WebSocket subscriptions.

```typescript
@Subscription(() => Comment)
commentAdded() {
  return pubSub.asyncIterator('commentAdded');
}

@Mutation(() => Comment)
async addComment(@Args('input') input: CreateCommentInput) {
  const comment = await this.service.create(input);
  pubSub.publish('commentAdded', { commentAdded: comment });
  return comment;
}
```

---

### Q181. What is `@nestjs/microservices`?

**Answer:** Build microservices using TCP, Redis, NATS, Kafka, RabbitMQ, gRPC, etc.

```typescript
// main.ts - hybrid app
const app = await NestFactory.create(AppModule);
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.TCP,
  options: { host: 'localhost', port: 3001 },
});
await app.startAllMicroservices();
await app.listen(3000);
```

---

### Q182. What is `@MessagePattern()`?

**Answer:** Handles incoming microservice messages by pattern.

```typescript
@Controller()
export class MathController {
  @MessagePattern({ cmd: 'sum' })
  sum(@Payload() data: number[]): number {
    return data.reduce((a, b) => a + b, 0);
  }
}
```

---

### Q183. What is `@EventPattern()`?

**Answer:** Handles event-based microservice messages (fire-and-forget).

```typescript
@EventPattern('user_created')
handleUserCreated(@Payload() data: UserCreatedEvent) {
  console.log('New user:', data.userId);
}
```

---

### Q184. What is `ClientProxy`?

**Answer:** Client for sending messages to microservices.

```typescript
@Injectable()
export class AppService {
  constructor(@Inject('MATH_SERVICE') private client: ClientProxy) {}

  accumulate(data: number[]) {
    return this.client.send({ cmd: 'sum' }, data);
  }
}
```

---

### Q185. What is gRPC in NestJS?

**Answer:** High-performance RPC using Protocol Buffers.

```typescript
// main.ts
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.GRPC,
  options: {
    package: 'hero',
    protoPath: join(__dirname, 'hero/hero.proto'),
  },
});

@GrpcMethod('HeroService', 'FindOne')
findOne(data: { id: number }): Hero {
  return this.heroesService.findOne(data.id);
}
```

---

### Q186. What is `@GrpcMethod()`?

**Answer:** Maps a method to a gRPC service method.

```typescript
@Controller()
export class HeroesController {
  @GrpcMethod('HeroService', 'FindOne')
  findOne(data: HeroById): Hero {
    return this.service.findOne(data.id);
  }

  @GrpcStreamMethod('HeroService', 'FindMany')
  findMany(data: Observable<HeroById>): Observable<Hero> {
    return data.pipe(map(({ id }) => this.service.findOne(id)));
  }
}
```

---

### Q187. What is Kafka transport?

**Answer:** Event streaming with Apache Kafka.

```typescript
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.KAFKA,
  options: {
    client: { brokers: ['localhost:9092'] },
    consumer: { groupId: 'nestjs-consumer' },
  },
});

@EventPattern('user.created')
handleUserCreated(@Payload() message: any, @Ctx() context: KafkaContext) {
  const original = context.getMessage();
}
```

---

### Q188. What is RabbitMQ transport?

**Answer:** Message broker integration for reliable messaging.

```typescript
app.connectMicroservice({
  transport: Transport.RMQ,
  options: {
    urls: ['amqp://localhost:5672'],
    queue: 'cats_queue',
    queueOptions: { durable: false },
  },
});
```

---

### Q189. What is `@Payload()` in microservices?

**Answer:** Extracts the message payload in microservice handlers.

```typescript
@MessagePattern('get_user')
getUser(@Payload() data: { id: number }) {
  return this.usersService.findOne(data.id);
}
```

---

### Q190. What is `@Ctx()` in microservices?

**Answer:** Provides the transport-specific context object.

```typescript
@EventPattern('order_placed')
handleOrder(@Payload() data: any, @Ctx() context: RmqContext) {
  const channel = context.getChannelRef();
  const originalMsg = context.getMessage();
  channel.ack(originalMsg);
}
```

---

### Q191. What is Hybrid Application?

**Answer:** An app that serves both HTTP and microservice transports simultaneously.

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.connectMicroservice({ transport: Transport.TCP, options: { port: 3001 } });
  await app.startAllMicroservices();
  await app.listen(3000);
}
```

---

### Q192. What is `@nestjs/jwt`?

**Answer:** JWT token generation and verification module.

```typescript
JwtModule.register({
  secret: 'secretKey',
  signOptions: { expiresIn: '60s' },
});

@Injectable()
export class AuthService {
  constructor(private jwtService: JwtService) {}

  login(user: User) {
    const payload = { sub: user.id, email: user.email };
    return { access_token: this.jwtService.sign(payload) };
  }
}
```

---

### Q193. What is `@nestjs/jwt` async registration?

**Answer:** Configure JWT module asynchronously.

```typescript
JwtModule.registerAsync({
  imports: [ConfigModule],
  useFactory: (config: ConfigService) => ({
    secret: config.get('JWT_SECRET'),
    signOptions: { expiresIn: config.get('JWT_EXPIRES_IN') },
  }),
  inject: [ConfigService],
})
```

---

### Q194. What is Refresh Token pattern?

**Answer:** Short-lived access tokens + long-lived refresh tokens for security.

```typescript
@Injectable()
export class AuthService {
  login(user: User) {
    const payload = { sub: user.id };
    return {
      access_token: this.jwt.sign(payload, { expiresIn: '15m' }),
      refresh_token: this.jwt.sign(payload, { expiresIn: '7d' }),
    };
  }

  refresh(refreshToken: string) {
    const payload = this.jwt.verify(refreshToken);
    return { access_token: this.jwt.sign({ sub: payload.sub }, { expiresIn: '15m' }) };
  }
}
```

---

### Q195. What is `@nestjs/typeorm`?

**Answer:** TypeORM integration for relational databases.

```typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'user',
  password: 'pass',
  database: 'mydb',
  entities: [User],
  synchronize: true,
});

TypeOrmModule.forFeature([User]); // in feature module
```

---

### Q196. What is `@InjectRepository()`?

**Answer:** Injects a TypeORM repository into a service.

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private usersRepo: Repository<User>,
  ) {}

  findAll() { return this.usersRepo.find(); }
  findOne(id: number) { return this.usersRepo.findOne({ where: { id } }); }
  create(dto: CreateUserDto) { return this.usersRepo.save(dto); }
}
```

---

### Q197. What is `@nestjs/mongoose`?

**Answer:** MongoDB integration using Mongoose ODM.

```typescript
MongooseModule.forRoot('mongodb://localhost/nest');

@Module({
  imports: [MongooseModule.forFeature([{ name: Cat.name, schema: CatSchema }])],
})
export class CatsModule {}

@Injectable()
export class CatsService {
  constructor(@InjectModel(Cat.name) private catModel: Model<CatDocument>) {}
}
```

---

### Q198. What is `@InjectModel()`?

**Answer:** Injects a Mongoose model into a service.

```typescript
@Injectable()
export class CatsService {
  constructor(@InjectModel(Cat.name) private catModel: Model<CatDocument>) {}

  create(dto: CreateCatDto) {
    return new this.catModel(dto).save();
  }

  findAll() {
    return this.catModel.find().exec();
  }
}
```

---

### Q199. What is `@nestjs/sequelize`?

**Answer:** Sequelize ORM integration for SQL databases.

```typescript
SequelizeModule.forRoot({
  dialect: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'root',
  password: 'root',
  database: 'test',
  models: [User],
});

@InjectModel(User)
private userModel: typeof User;
```

---

### Q200. What is `@nestjs/prisma`?

**Answer:** Community pattern using Prisma ORM with NestJS (via custom service).

```typescript
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}

@Injectable()
export class UsersService {
  constructor(private prisma: PrismaService) {}

  findAll() { return this.prisma.user.findMany(); }
}
```

---

## Part 3: Database & Persistence

### Q201. What is TypeORM Entity?

**Answer:** A class mapped to a database table using decorators.

```typescript
@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 100 })
  name: string;

  @Column({ unique: true })
  email: string;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

---

### Q202. What is `@OneToMany` relationship?

**Answer:** Defines a one-to-many relationship between entities.

```typescript
@Entity()
export class User {
  @OneToMany(() => Post, post => post.author)
  posts: Post[];
}

@Entity()
export class Post {
  @ManyToOne(() => User, user => user.posts)
  author: User;

  @Column()
  authorId: number;
}
```

---

### Q203. What is `@ManyToMany` relationship?

**Answer:** Defines a many-to-many relationship with a join table.

```typescript
@Entity()
export class Student {
  @ManyToMany(() => Course, course => course.students)
  @JoinTable()
  courses: Course[];
}

@Entity()
export class Course {
  @ManyToMany(() => Student, student => student.courses)
  students: Student[];
}
```

---

### Q204. What is `@OneToOne` relationship?

**Answer:** One entity relates to exactly one other entity.

```typescript
@Entity()
export class User {
  @OneToOne(() => Profile, profile => profile.user, { cascade: true })
  @JoinColumn()
  profile: Profile;
}
```

---

### Q205. What are TypeORM migrations?

**Answer:** Version-controlled database schema changes.

```typescript
// migration file
export class CreateUsers1234567890 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      CREATE TABLE "users" (
        "id" SERIAL PRIMARY KEY,
        "email" VARCHAR NOT NULL UNIQUE
      )
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP TABLE "users"`);
  }
}
```

---

### Q206. How do you run TypeORM migrations in NestJS?

**Answer:** Configure in TypeORM options and use CLI.

```bash
npm run typeorm migration:generate -- -n CreateUsers
npm run typeorm migration:run
npm run typeorm migration:revert
```

---

### Q207. What is `synchronize: true` and why avoid in production?

**Answer:** Auto-syncs schema with entities. Dangerous in production — can cause data loss. Use migrations instead.

```typescript
TypeOrmModule.forRoot({
  synchronize: process.env.NODE_ENV !== 'production',
  migrations: ['dist/migrations/*.js'],
  migrationsRun: true,
})
```

---

### Q208. What is Query Builder in TypeORM?

**Answer:** Fluent API for complex SQL queries.

```typescript
const users = await this.usersRepo
  .createQueryBuilder('user')
  .leftJoinAndSelect('user.posts', 'post')
  .where('user.active = :active', { active: true })
  .andWhere('user.email LIKE :email', { email: '%@gmail.com' })
  .orderBy('user.createdAt', 'DESC')
  .skip(10)
  .take(10)
  .getMany();
```

---

### Q209. What is Repository pattern in TypeORM?

**Answer:** Encapsulates data access logic using TypeORM's Repository API.

```typescript
@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}

  async findActiveUsers() {
    return this.repo.find({ where: { active: true }, relations: ['posts'] });
  }

  async softDelete(id: number) {
    return this.repo.softDelete(id);
  }
}
```

---

### Q210. What is Custom Repository in TypeORM?

**Answer:** Extend repository with custom methods using `@EntityRepository()` (legacy) or custom provider pattern.

```typescript
@Injectable()
export class UserRepository extends Repository<User> {
  findByEmail(email: string) {
    return this.createQueryBuilder('user')
      .where('user.email = :email', { email })
      .getOne();
  }
}
```

---

### Q211. What is `@Transaction()` in TypeORM?

**Answer:** Wraps operations in a database transaction.

```typescript
async transferFunds(fromId: number, toId: number, amount: number) {
  return this.dataSource.transaction(async (manager) => {
    await manager.decrement(Account, { id: fromId }, 'balance', amount);
    await manager.increment(Account, { id: toId }, 'balance', amount);
  });
}
```

---

### Q212. What is DataSource in TypeORM?

**Answer:** Central connection manager (replaces deprecated Connection).

```typescript
@Injectable()
export class AppService {
  constructor(private dataSource: DataSource) {}

  async runTransaction() {
    const queryRunner = this.dataSource.createQueryRunner();
    await queryRunner.connect();
    await queryRunner.startTransaction();
    try {
      // operations
      await queryRunner.commitTransaction();
    } catch (err) {
      await queryRunner.rollbackTransaction();
    } finally {
      await queryRunner.release();
    }
  }
}
```

---

### Q213. What is Soft Delete in TypeORM?

**Answer:** Marks records as deleted without removing them.

```typescript
@Entity()
export class User {
  @DeleteDateColumn()
  deletedAt: Date;
}

// Usage
await repo.softDelete(id);
await repo.restore(id);
await repo.find({ withDeleted: true });
```

---

### Q214. What is Mongoose Schema?

**Answer:** Defines MongoDB document structure.

```typescript
@Schema({ timestamps: true })
export class Cat {
  @Prop({ required: true })
  name: string;

  @Prop()
  age: number;

  @Prop({ type: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Owner' }] })
  owners: Owner[];
}

export const CatSchema = SchemaFactory.createForClass(Cat);
```

---

### Q215. What is `@Prop()` decorator?

**Answer:** Defines a property in a Mongoose schema class.

```typescript
@Prop({ required: true, unique: true, lowercase: true })
email: string;

@Prop({ default: false })
isActive: boolean;

@Prop({ enum: ['user', 'admin'], default: 'user' })
role: string;
```

---

### Q216. What is Mongoose Virtual property?

**Answer:** Computed property not stored in MongoDB.

```typescript
CatSchema.virtual('fullInfo').get(function () {
  return `${this.name} (${this.age} years old)`;
});
```

---

### Q217. What is Mongoose Middleware (Hooks)?

**Answer:** Pre/post hooks for document operations.

```typescript
CatSchema.pre('save', async function (next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 10);
  }
  next();
});
```

---

### Q218. What is Population in Mongoose?

**Answer:** Replaces referenced IDs with actual documents.

```typescript
async findOneWithOwner(id: string) {
  return this.catModel.findById(id).populate('owners').exec();
}

async findWithSelect(id: string) {
  return this.catModel.findById(id).populate('owners', 'name email').exec();
}
```

---

### Q219. What is Aggregation in Mongoose?

**Answer:** Complex data processing pipeline.

```typescript
async getStatsByCategory() {
  return this.productModel.aggregate([
    { $match: { active: true } },
    { $group: { _id: '$category', total: { $sum: '$price' }, count: { $sum: 1 } } },
    { $sort: { total: -1 } },
  ]);
}
```

---

### Q220. What is Index in database?

**Answer:** Improves query performance on frequently searched columns.

```typescript
// TypeORM
@Column()
@Index()
email: string;

@Entity()
@Index(['firstName', 'lastName'])
export class User {}

// Mongoose
@Prop({ index: true })
email: string;
CatSchema.index({ name: 1, age: -1 });
```

---

### Q221. What is Database Seeding?

**Answer:** Populating database with initial/test data.

```typescript
@Injectable()
export class SeedService implements OnModuleInit {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}

  async onModuleInit() {
    const count = await this.repo.count();
    if (count === 0) {
      await this.repo.save([
        { name: 'Admin', email: 'admin@example.com', role: 'admin' },
        { name: 'User', email: 'user@example.com', role: 'user' },
      ]);
    }
  }
}
```

---

### Q222. What is Connection Pooling?

**Answer:** Reuses database connections for efficiency.

```typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  extra: {
    max: 20,          // max connections
    min: 5,           // min connections
    idleTimeoutMillis: 30000,
  },
})
```

---

### Q223. What is Read Replica configuration?

**Answer:** Separate read/write database connections.

```typescript
TypeOrmModule.forRoot({
  type: 'postgres',
  replication: {
    master: { host: 'master.db.com', port: 5432, username: 'user', password: 'pass', database: 'db' },
    slaves: [{ host: 'slave.db.com', port: 5432, username: 'user', password: 'pass', database: 'db' }],
  },
})
```

---

### Q224. What is `@nestjs/typeorm` Subscriber?

**Answer:** Listens to entity lifecycle events.

```typescript
@EventSubscriber()
export class UserSubscriber implements EntitySubscriberInterface<User> {
  listenTo() { return User; }

  beforeInsert(event: InsertEvent<User>) {
    event.entity.email = event.entity.email.toLowerCase();
  }
}
```

---

### Q225. What is Pagination pattern?

**Answer:** Return paginated results with metadata.

```typescript
async findAll(page = 1, limit = 10) {
  const [data, total] = await this.repo.findAndCount({
    skip: (page - 1) * limit,
    take: limit,
    order: { createdAt: 'DESC' },
  });
  return {
    data,
    meta: { total, page, limit, totalPages: Math.ceil(total / limit) },
  };
}
```

---

### Q226. What is Cursor-based Pagination?

**Answer:** More efficient pagination using cursor instead of offset.

```typescript
async findCursor(cursor?: string, limit = 10) {
  const query = this.repo.createQueryBuilder('item')
    .orderBy('item.id', 'ASC')
    .take(limit + 1);
  if (cursor) query.where('item.id > :cursor', { cursor });
  const items = await query.getMany();
  const hasNext = items.length > limit;
  if (hasNext) items.pop();
  return { data: items, nextCursor: hasNext ? items[items.length - 1].id : null };
}
```

---

### Q227. What is Eager vs Lazy Loading?

**Answer:** Eager loads relations automatically; lazy loads on access.

```typescript
// Eager
@ManyToOne(() => User, user => user.posts, { eager: true })
author: User;

// Lazy (default) - load explicitly
const post = await repo.findOne({ where: { id }, relations: ['author'] });
```

---

### Q228. What is N+1 Query Problem?

**Answer:** Loading N related entities with N+1 queries. Fix with joins or eager loading.

```typescript
// Bad: N+1 queries
const users = await repo.find();
for (const user of users) {
  user.posts = await postRepo.find({ where: { authorId: user.id } });
}

// Good: single query with join
const users = await repo.find({ relations: ['posts'] });
```

---

### Q229. What is Database Transaction Isolation?

**Answer:** Controls concurrent transaction behavior (READ COMMITTED, SERIALIZABLE, etc.).

```typescript
await this.dataSource.transaction('SERIALIZABLE', async (manager) => {
  const account = await manager.findOne(Account, { where: { id: 1 }, lock: { mode: 'pessimistic_write' } });
  account.balance -= 100;
  await manager.save(account);
});
```

---

### Q230. What is Optimistic Locking?

**Answer:** Uses version column to detect concurrent modifications.

```typescript
@Entity()
export class Product {
  @VersionColumn()
  version: number;
}

// Throws OptimisticLockVersionMismatchError on conflict
await repo.save(product);
```

---

### Q231. What is Raw SQL query in TypeORM?

**Answer:** Execute raw SQL when ORM is insufficient.

```typescript
const users = await this.repo.query(
  'SELECT * FROM users WHERE created_at > $1',
  [new Date('2024-01-01')],
);

// Query builder raw
const result = await this.repo
  .createQueryBuilder('user')
  .select('user.id', 'id')
  .addSelect('COUNT(post.id)', 'postCount')
  .leftJoin('user.posts', 'post')
  .groupBy('user.id')
  .getRawMany();
```

---

### Q232. What is `@Column()` options?

**Answer:** Configure column type, nullable, default, unique, etc.

```typescript
@Column({ type: 'varchar', length: 255, nullable: false, unique: true })
email: string;

@Column({ type: 'decimal', precision: 10, scale: 2, default: 0 })
price: number;

@Column({ type: 'jsonb', nullable: true })
metadata: Record<string, any>;
```

---

### Q233. What is Embedded Entity?

**Answer:** Embeds one entity's columns into another table.

```typescript
@Entity()
export class User {
  @Column(() => Address)
  address: Address;
}

export class Address {
  @Column() street: string;
  @Column() city: string;
  @Column() zipCode: string;
}
```

---

### Q234. What is Tree Entity in TypeORM?

**Answer:** Hierarchical data structures (nested sets, materialized paths).

```typescript
@Entity()
@Tree('closure-table')
export class Category {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @TreeChildren()
  children: Category[];

  @TreeParent()
  parent: Category;
}
```

---

### Q235. What is Database View in TypeORM?

**Answer:** Map to a database view instead of a table.

```typescript
@ViewEntity({
  expression: (dataSource) =>
    dataSource.createQueryBuilder()
      .select('user.id', 'id')
      .addSelect('COUNT(post.id)', 'postCount')
      .from(User, 'user')
      .leftJoin('user.posts', 'post')
      .groupBy('user.id'),
})
export class UserStatsView {
  @ViewColumn()
  id: number;

  @ViewColumn()
  postCount: number;
}
```

---

### Q236. What is `@nestjs/typeorm` autoLoadEntities?

**Answer:** Automatically loads entities registered via `forFeature()`.

```typescript
TypeOrmModule.forRoot({
  autoLoadEntities: true, // no need to list all entities manually
  // entities: [] - not needed
})
```

---

### Q237. What is Multiple Database Connections?

**Answer:** Connect to multiple databases in one app.

```typescript
TypeOrmModule.forRoot({ name: 'users', type: 'postgres', ... });
TypeOrmModule.forRoot({ name: 'analytics', type: 'mysql', ... });

@InjectRepository(User, 'users')
private usersRepo: Repository<User>;

@InjectRepository(Event, 'analytics')
private eventsRepo: Repository<Event>;
```

---

### Q238. What is Redis with NestJS?

**Answer:** Use Redis for caching, sessions, pub/sub via `@nestjs/cache-manager` or `ioredis`.

```typescript
CacheModule.register({
  store: redisStore,
  host: 'localhost',
  port: 6379,
  ttl: 600,
});

// Direct ioredis
@Injectable()
export class RedisService {
  private client = new Redis({ host: 'localhost', port: 6379 });
  async get(key: string) { return this.client.get(key); }
  async set(key: string, value: string, ttl?: number) {
    ttl ? await this.client.setex(key, ttl, value) : await this.client.set(key, value);
  }
}
```

---

### Q239. What is Database Health Check?

**Answer:** Monitor database connectivity with Terminus.

```typescript
@HealthCheck()
check() {
  return this.health.check([
    () => this.typeOrm.pingCheck('database', { timeout: 3000 }),
  ]);
}
```

---

### Q240. What is `@Check()` constraint?

**Answer:** Database-level check constraint on entity.

```typescript
@Entity()
@Check(`"age" >= 0`)
export class User {
  @Column()
  age: number;
}
```

---

### Q241. What is Unique Constraint?

**Answer:** Ensures column values are unique.

```typescript
@Entity()
@Unique(['email'])
@Unique('UQ_name_age', ['firstName', 'lastName'])
export class User {
  @Column({ unique: true })
  email: string;
}
```

---

### Q242. What is Composite Primary Key?

**Answer:** Primary key made of multiple columns.

```typescript
@Entity()
export class OrderItem {
  @PrimaryColumn()
  orderId: number;

  @PrimaryColumn()
  productId: number;

  @Column()
  quantity: number;
}
```

---

### Q243. What is `@Generated()` column?

**Answer:** Database-generated values (UUID, increment).

```typescript
@PrimaryGeneratedColumn('uuid')
id: string;

@Column()
@Generated('uuid')
uuid: string;
```

---

### Q244. What is Enum Column in TypeORM?

**Answer:** Store enum values in database.

```typescript
enum UserRole { ADMIN = 'admin', USER = 'user', MODERATOR = 'moderator' }

@Entity()
export class User {
  @Column({ type: 'enum', enum: UserRole, default: UserRole.USER })
  role: UserRole;
}
```

---

### Q245. What is Array Column in PostgreSQL?

**Answer:** Store array values natively.

```typescript
@Column('text', { array: true, default: [] })
tags: string[];

@Column('int', { array: true })
scores: number[];
```

---

### Q246. What is Full-Text Search?

**Answer:** Search text efficiently using database FTS features.

```typescript
// PostgreSQL
@Column({ type: 'tsvector', select: false })
searchVector: string;

async search(query: string) {
  return this.repo.createQueryBuilder('post')
    .where(`post.searchVector @@ plainto_tsquery(:query)`, { query })
    .getMany();
}
```

---

### Q247. What is Database Backup strategy in NestJS apps?

**Answer:** Use scheduled tasks + database tools for automated backups.

```typescript
@Cron(CronExpression.EVERY_DAY_AT_2AM)
async backupDatabase() {
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
  await exec(`pg_dump -U user mydb > /backups/backup-${timestamp}.sql`);
  this.logger.log('Database backup completed');
}
```

---

### Q248. What is CQRS with `@nestjs/cqrs`?

**Answer:** Separates read (queries) and write (commands) operations.

```typescript
// Command
export class CreateUserCommand {
  constructor(public readonly email: string, public readonly name: string) {}
}

@CommandHandler(CreateUserCommand)
export class CreateUserHandler implements ICommandHandler<CreateUserCommand> {
  async execute(command: CreateUserCommand) {
    return this.repo.save({ email: command.email, name: command.name });
  }
}

// Query
@QueryHandler(GetUserQuery)
export class GetUserHandler implements IQueryHandler<GetUserQuery> {
  async execute(query: GetUserQuery) {
    return this.repo.findOne({ where: { id: query.id } });
  }
}
```

---

### Q249. What is Event Sourcing with CQRS?

**Answer:** Store state changes as a sequence of events.

```typescript
@EventsHandler(UserCreatedEvent)
export class UserCreatedHandler implements IEventHandler<UserCreatedEvent> {
  handle(event: UserCreatedEvent) {
    console.log(`User created: ${event.userId}`);
    // Update read model, send notification, etc.
  }
}

// Publish event
this.eventBus.publish(new UserCreatedEvent(user.id, user.email));
```

---

### Q250. What is Saga pattern in NestJS?

**Answer:** Manages distributed transactions across microservices.

```typescript
@Saga()
orderSaga = (events$: Observable<any>): Observable<ICommand> => {
  return events$.pipe(
    ofType(OrderCreatedEvent),
    map(event => new ProcessPaymentCommand(event.orderId, event.amount)),
  );
};
```

---

### Q251. What is Repository vs Active Record pattern?

**Answer:** Repository separates data access from entity; Active Record combines them. TypeORM supports both.

```typescript
// Repository pattern (recommended)
@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}
}

// Active Record
const user = new User();
user.name = 'John';
await user.save();
```

---

### Q252. What is `@Index()` with partial index?

**Answer:** Index only rows matching a condition (PostgreSQL).

```typescript
@Index('idx_active_users', ['email'], { where: '"isActive" = true' })
@Entity()
export class User {}
```

---

### Q253. What is Database Connection Retry?

**Answer:** Retry failed database connections on startup.

```typescript
TypeOrmModule.forRootAsync({
  useFactory: () => ({
    type: 'postgres',
    retryAttempts: 10,
    retryDelay: 3000,
    autoLoadEntities: true,
  }),
})
```

---

### Q254. What is `@BeforeInsert()` TypeORM hook?

**Answer:** Entity listener called before insert.

```typescript
@Entity()
export class User {
  @BeforeInsert()
  setDefaults() {
    this.createdAt = new Date();
    this.slug = slugify(this.name);
  }
}
```

---

### Q255. What is `@AfterLoad()` hook?

**Answer:** Called after entity is loaded from database.

```typescript
@Entity()
export class User {
  @Column({ select: false })
  password: string;

  @AfterLoad()
  hidePassword() {
    delete this.password;
  }
}
```

---

### Q256. What is MongoDB Text Index search?

**Answer:** Full-text search on MongoDB collections.

```typescript
PostSchema.index({ title: 'text', content: 'text' });

async search(query: string) {
  return this.postModel.find({ $text: { $search: query } }).exec();
}
```

---

### Q257. What is Geospatial query in MongoDB?

**Answer:** Query documents by geographic location.

```typescript
@Prop({ type: { type: String, enum: ['Point'] }, coordinates: [Number] })
location: { type: string; coordinates: [number, number] };

async findNearby(lng: number, lat: number, maxDistance: number) {
  return this.storeModel.find({
    location: { $near: { $geometry: { type: 'Point', coordinates: [lng, lat] }, $maxDistance: maxDistance } },
  });
}
```

---

### Q258. What is Database Logging in TypeORM?

**Answer:** Enable SQL query logging for debugging.

```typescript
TypeOrmModule.forRoot({
  logging: ['query', 'error'],
  logger: 'advanced-console',
})
```

---

### Q259. What is `@Exclude()` for serialization?

**Answer:** Exclude fields from API responses using class-transformer.

```typescript
@Entity()
export class User {
  @Column() name: string;
  @Column() @Exclude() password: string;
}

app.useGlobalInterceptors(new ClassSerializerInterceptor(app.get(Reflector)));
```

---

### Q260. What is `@Expose()` decorator?

**Answer:** Explicitly expose a property during serialization.

```typescript
export class UserResponseDto {
  @Expose() id: number;
  @Expose()
  @Transform(({ obj }) => `${obj.firstName} ${obj.lastName}`)
  displayName: string;
}
```

---

### Q261. What is Database Naming Strategy?

**Answer:** Controls table/column naming conventions.

```typescript
import { SnakeNamingStrategy } from 'typeorm-naming-strategies';

TypeOrmModule.forRoot({ namingStrategy: new SnakeNamingStrategy() })
```

---

### Q262. What is `@RelationId()`?

**Answer:** Loads only the foreign key without joining the relation.

```typescript
@Entity()
export class Post {
  @ManyToOne(() => User) author: User;
  @RelationId((post: Post) => post.author) authorId: number;
}
```

---

### Q263. What is Bulk Insert in TypeORM?

**Answer:** Insert multiple records efficiently.

```typescript
await this.repo.insert([
  { name: 'User 1', email: 'u1@test.com' },
  { name: 'User 2', email: 'u2@test.com' },
]);
```

---

### Q264. What is Upsert operation?

**Answer:** Insert or update if record exists.

```typescript
await this.repo.upsert({ email: 'john@test.com', name: 'John' }, ['email']);
```

---

### Q265. What is Database Sharding awareness?

**Answer:** Design entities and queries for horizontally sharded databases.

```typescript
async findByTenant(tenantId: string) {
  return this.repo.find({ where: { tenantId } });
}
```

---

### Q266. What is `@JoinColumn()` options?

**Answer:** Configures the foreign key column in relationships.

```typescript
@ManyToOne(() => User)
@JoinColumn({ name: 'author_id', referencedColumnName: 'id' })
author: User;
```

---

### Q267. What is Cascade options in relations?

**Answer:** Automatically persist related entities.

```typescript
@OneToMany(() => Comment, comment => comment.post, { cascade: true })
comments: Comment[];
```

---

### Q268. What is `@Entity()` inheritance?

**Answer:** Single Table, Concrete Table, or Class Table inheritance.

```typescript
@Entity()
@TableInheritance({ column: { type: 'varchar', name: 'type' } })
export class Content { @PrimaryGeneratedColumn() id: number; }

@ChildEntity()
export class Post extends Content { @Column() title: string; }
```

---

### Q269. What is Query Result Caching in TypeORM?

**Answer:** Cache query results at ORM level.

```typescript
const users = await this.repo.find({
  where: { active: true },
  cache: { id: 'active_users', milliseconds: 60000 },
});
```

---

### Q270. What is `@Column()` transformer?

**Answer:** Transform values on read/write.

```typescript
@Column({
  transformer: {
    to: (value: string) => value.toLowerCase(),
    from: (value: string) => value,
  },
})
email: string;
```

---

### Q271. What is Database Connection Health in startup?

**Answer:** Verify DB connection during app bootstrap.

```typescript
@Injectable()
export class DatabaseService implements OnModuleInit {
  constructor(private dataSource: DataSource) {}
  async onModuleInit() {
    if (!this.dataSource.isInitialized) throw new Error('Database connection failed');
  }
}
```

---

### Q272. What is `@Column()` with generated UUID?

**Answer:** Auto-generate UUID on insert.

```typescript
@PrimaryColumn('uuid')
@Generated('uuid')
id: string;
```

---

### Q273. What is MongoDB Change Streams?

**Answer:** Watch real-time changes to collections.

```typescript
onModuleInit() {
  this.orderModel.watch().on('change', (change) => {
    console.log('Order changed:', change);
  });
}
```

---

### Q274. What is Database Audit Trail?

**Answer:** Track who changed what and when.

```typescript
@Entity()
export class AuditLog {
  @PrimaryGeneratedColumn() id: number;
  @Column() entityType: string;
  @Column() entityId: string;
  @Column() action: 'CREATE' | 'UPDATE' | 'DELETE';
  @Column('jsonb') changes: Record<string, any>;
  @Column() userId: string;
  @CreateDateColumn() createdAt: Date;
}
```

---

### Q275. What is `@Column()` nullable vs undefined?

**Answer:** `nullable: true` allows NULL in DB; TypeScript optional allows undefined in code.

```typescript
@Column({ nullable: true }) bio: string | null;
@Column({ nullable: false, default: '' }) title: string;
```

---

### Q276. What is Database Deadlock handling?

**Answer:** Retry transactions that fail due to deadlocks.

```typescript
async withRetry<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try { return await fn(); }
    catch (err) {
      if (err.code === '40P01' && i < maxRetries - 1) continue;
      throw err;
    }
  }
}
```

---

### Q277. What is `@Column()` enum array?

**Answer:** Store array of enum values (PostgreSQL).

```typescript
@Column({ type: 'enum', enum: Permission, array: true, default: [] })
permissions: Permission[];
```

---

### Q278. What is Database Schema Validation?

**Answer:** Validate entity schema matches database on startup.

```typescript
async validateSchema() {
  for (const entity of this.dataSource.entityMetadatas) {
    const exists = await this.dataSource.query(
      `SELECT EXISTS (SELECT FROM information_schema.tables WHERE table_name = '${entity.tableName}')`,
    );
    if (!exists[0].exists) throw new Error(`Table ${entity.tableName} missing`);
  }
}
```

---

### Q279. What is Multi-tenancy with Row-Level Security?

**Answer:** Isolate tenant data using application filters or DB RLS.

```typescript
@Injectable({ scope: Scope.REQUEST })
export class TenantService {
  constructor(@Inject(REQUEST) private request: Request) {}
  getTenantId() { return this.request.headers['x-tenant-id'] as string; }
}
```

---

### Q280. What is Database Connection String configuration?

**Answer:** Use single DATABASE_URL for simplified config.

```typescript
TypeOrmModule.forRootAsync({
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    url: config.get('DATABASE_URL'),
    ssl: config.get('NODE_ENV') === 'production' ? { rejectUnauthorized: false } : false,
    autoLoadEntities: true,
  }),
  inject: [ConfigService],
})
```

---

## Part 4: Authentication & Security

### Q281. How do you implement JWT authentication in NestJS?

**Answer:** Use `@nestjs/jwt` + `@nestjs/passport` with JwtStrategy and AuthGuard.

```typescript
@Module({
  imports: [
    PassportModule,
    JwtModule.registerAsync({
      useFactory: (config: ConfigService) => ({
        secret: config.get('JWT_SECRET'),
        signOptions: { expiresIn: '1h' },
      }),
      inject: [ConfigService],
    }),
  ],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

---

### Q282. How do you hash passwords in NestJS?

**Answer:** Use bcrypt before storing passwords.

```typescript
import * as bcrypt from 'bcrypt';

async hashPassword(password: string) {
  return bcrypt.hash(password, 12);
}

async validatePassword(password: string, hash: string) {
  return bcrypt.compare(password, hash);
}
```

---

### Q283. What is RBAC (Role-Based Access Control)?

**Answer:** Control access based on user roles using guards and decorators.

```typescript
@Roles('admin', 'moderator')
@UseGuards(JwtAuthGuard, RolesGuard)
@Delete(':id')
remove(@Param('id') id: string) {}
```

---

### Q284. What is ABAC (Attribute-Based Access Control)?

**Answer:** Access decisions based on attributes of user, resource, and environment.

```typescript
canActivate(context: ExecutionContext): boolean {
  const { user, params } = context.switchToHttp().getRequest();
  return user.id === params.userId || user.role === 'admin';
}
```

---

### Q285. What is OAuth2 in NestJS?

**Answer:** Third-party authentication via Google, GitHub, etc.

```typescript
@Injectable()
export class GoogleStrategy extends PassportStrategy(Strategy, 'google') {
  constructor() {
    super({
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: '/auth/google/callback',
      scope: ['email', 'profile'],
    });
  }
  async validate(accessToken: string, refreshToken: string, profile: any) {
    return { email: profile.emails[0].value, name: profile.displayName };
  }
}
```

---

### Q286. What is Two-Factor Authentication (2FA)?

**Answer:** Additional security layer using TOTP codes.

```typescript
import * as speakeasy from 'speakeasy';

generateSecret(email: string) {
  return speakeasy.generateSecret({ name: `MyApp (${email})` });
}

verifyToken(secret: string, token: string) {
  return speakeasy.totp.verify({ secret, encoding: 'base32', token, window: 1 });
}
```

---

### Q287. What is API Key authentication?

**Answer:** Authenticate requests using API keys in headers.

```typescript
@Injectable()
export class ApiKeyGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const apiKey = context.switchToHttp().getRequest().headers['x-api-key'];
    return apiKey === process.env.API_KEY;
  }
}
```

---

### Q288. What is Helmet in NestJS?

**Answer:** Sets security-related HTTP headers to protect against common vulnerabilities.

```typescript
import helmet from 'helmet';
app.use(helmet());
```

---

### Q289. What is CSRF protection?

**Answer:** Prevent Cross-Site Request Forgery attacks.

```typescript
import * as csurf from 'csurf';
app.use(csurf({ cookie: true }));
```

---

### Q290. What is Rate Limiting per user?

**Answer:** Limit requests per authenticated user, not just IP.

```typescript
@Injectable()
export class UserThrottlerGuard extends ThrottlerGuard {
  protected getTracker(req: Record<string, any>): string {
    return req.user?.id ?? req.ip;
  }
}
```

---

### Q291. What is session-based authentication?

**Answer:** Store user session on server using express-session.

```typescript
import * as session from 'express-session';
app.use(session({ secret: 'secret', resave: false, saveUninitialized: false }));
app.use(passport.initialize());
app.use(passport.session());
```

---

### Q292. What is Passport serialize/deserialize?

**Answer:** Store minimal user data in session.

```typescript
passport.serializeUser((user, done) => done(null, user.id));
passport.deserializeUser(async (id, done) => {
  const user = await usersService.findOne(id);
  done(null, user);
});
```

---

### Q293. What is `@CurrentUser()` custom decorator?

**Answer:** Extract authenticated user from request.

```typescript
export const CurrentUser = createParamDecorator(
  (data: keyof User | undefined, ctx: ExecutionContext) => {
    const user = ctx.switchToHttp().getRequest().user;
    return data ? user?.[data] : user;
  },
);

@Get('profile')
getProfile(@CurrentUser() user: User) {}
```

---

### Q294. What is JWT payload best practices?

**Answer:** Include minimal claims; never store sensitive data in JWT.

```typescript
const payload = { sub: user.id, email: user.email, roles: user.roles };
// Never include: password, SSN, credit card numbers
return this.jwtService.sign(payload);
```

---

### Q295. What is Token Blacklisting?

**Answer:** Invalidate JWT tokens before expiry on logout.

```typescript
async blacklist(token: string, expiresIn: number) {
  await this.cache.set(`blacklist:${token}`, true, expiresIn * 1000);
}

async isBlacklisted(token: string) {
  return !!(await this.cache.get(`blacklist:${token}`));
}
```

---

### Q296. What is multiple Passport strategies?

**Answer:** Use different strategies for different routes.

```typescript
@UseGuards(AuthGuard('jwt')) @Get('profile') profile() {}
@UseGuards(AuthGuard('google')) @Get('google') googleAuth() {}
@UseGuards(AuthGuard('api-key')) @Get('api/data') apiData() {}
```

---

### Q297. What is Permission-based authorization?

**Answer:** Fine-grained access control using permissions.

```typescript
export const RequirePermissions = (...permissions: string[]) =>
  SetMetadata('permissions', permissions);

@RequirePermissions('users:delete')
@UseGuards(JwtAuthGuard, PermissionsGuard)
@Delete(':id') remove(@Param('id') id: string) {}
```

---

### Q298. What is custom Passport strategy?

**Answer:** Create fully custom authentication strategy.

```typescript
export class CustomStrategy extends PassportStrategy(Strategy, 'custom') {
  authenticate(req: Request) {
    const token = req.headers['x-custom-token'];
    if (!token) return this.fail('Missing token', 401);
    this.success({ id: 1, email: 'user@test.com' });
  }
}
```

---

### Q299. What is Content Security Policy?

**Answer:** Restrict resources the browser can load.

```typescript
app.use(helmet({
  contentSecurityPolicy: { directives: { defaultSrc: ["'self'"], scriptSrc: ["'self'"] } },
}));
```

---

### Q300. What is Input Sanitization?

**Answer:** Clean user input to prevent XSS attacks.

```typescript
@Injectable()
export class SanitizePipe implements PipeTransform {
  transform(value: any) {
    if (typeof value === 'string') {
      return sanitizeHtml(value, { allowedTags: [], allowedAttributes: {} });
    }
    return value;
  }
}
```

---

### Q301. What is SQL Injection prevention in NestJS?

**Answer:** Use parameterized queries via ORM; never concatenate user input into SQL.

```typescript
// Safe - parameterized
await repo.findOne({ where: { email: userInput } });

// Safe - query builder
await repo.createQueryBuilder('user')
  .where('user.email = :email', { email: userInput })
  .getOne();

// NEVER do this
await repo.query(`SELECT * FROM users WHERE email = '${userInput}'`);
```

---

### Q302. What is `@nestjs/passport` JWT refresh strategy?

**Answer:** Separate strategy for validating refresh tokens.

```typescript
@Injectable()
export class RefreshTokenStrategy extends PassportStrategy(Strategy, 'jwt-refresh') {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromBodyField('refresh_token'),
      secretOrKey: config.get('JWT_REFRESH_SECRET'),
      passReqToCallback: true,
    });
  }
  validate(req: Request, payload: JwtPayload) {
    return { ...payload, refreshToken: req.body.refresh_token };
  }
}
```

---

### Q303. What is `@nestjs/passport` anonymous auth?

**Answer:** Allow both authenticated and unauthenticated access.

```typescript
@Injectable()
export class OptionalJwtAuthGuard extends AuthGuard('jwt') {
  handleRequest(err, user) {
    return user; // returns undefined instead of throwing if no token
  }
}
```

---

### Q304. What is CORS security best practices?

**Answer:** Restrict origins in production; never use `*` with credentials.

```typescript
app.enableCors({
  origin: process.env.ALLOWED_ORIGINS?.split(','),
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

---

### Q305. What is `@nestjs/passport` LDAP strategy?

**Answer:** Authenticate against LDAP/Active Directory.

```typescript
@Injectable()
export class LdapStrategy extends PassportStrategy(Strategy, 'ldap') {
  constructor() {
    super({
      server: { url: 'ldap://ldap.example.com', bindDN: 'cn=admin', bindCredentials: 'password' },
      usernameField: 'username',
      passwordField: 'password',
    });
  }
}
```

---

### Q306. What is Security logging?

**Answer:** Log authentication events for audit and monitoring.

```typescript
@Injectable()
export class AuthService {
  async login(email: string, password: string, ip: string) {
    const user = await this.validateUser(email, password);
    if (!user) {
      this.logger.warn(`Failed login attempt for ${email} from ${ip}`);
      throw new UnauthorizedException();
    }
    this.logger.log(`Successful login for ${email} from ${ip}`);
    return this.generateTokens(user);
  }
}
```

---

### Q307. What is Password policy validation?

**Answer:** Enforce strong password requirements.

```typescript
export class RegisterDto {
  @IsString()
  @MinLength(8)
  @Matches(/((?=.*\d)|(?=.*\W+))(?![.\n])(?=.*[A-Z])(?=.*[a-z]).*$/, {
    message: 'Password must contain uppercase, lowercase, and number/special char',
  })
  password: string;
}
```

---

### Q308. What is Account lockout mechanism?

**Answer:** Lock account after failed login attempts.

```typescript
async validateUser(email: string, password: string) {
  const user = await this.usersService.findByEmail(email);
  if (user.lockUntil && user.lockUntil > new Date()) {
    throw new UnauthorizedException('Account locked. Try again later.');
  }
  const valid = await bcrypt.compare(password, user.password);
  if (!valid) {
    user.failedAttempts++;
    if (user.failedAttempts >= 5) user.lockUntil = new Date(Date.now() + 15 * 60 * 1000);
    await this.usersService.save(user);
    throw new UnauthorizedException();
  }
  user.failedAttempts = 0;
  return user;
}
```

---

### Q309. What is `@nestjs/passport` SAML strategy?

**Answer:** Enterprise SSO authentication via SAML 2.0.

```typescript
@Injectable()
export class SamlStrategy extends PassportStrategy(Strategy, 'saml') {
  constructor() {
    super({
      entryPoint: 'https://idp.example.com/sso',
      issuer: 'my-nestjs-app',
      callbackUrl: 'http://localhost:3000/auth/saml/callback',
      cert: fs.readFileSync('idp-cert.pem', 'utf-8'),
    });
  }
}
```

---

### Q310. What is Secure cookie configuration?

**Answer:** Set secure flags on session/auth cookies.

```typescript
app.use(session({
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    sameSite: 'strict',
    maxAge: 24 * 60 * 60 * 1000,
  },
}));
```

---

### Q311. What is `@nestjs/passport` Basic Auth?

**Answer:** HTTP Basic Authentication strategy.

```typescript
@Injectable()
export class BasicStrategy extends PassportStrategy(Strategy, 'basic') {
  constructor(private authService: AuthService) {
    super();
  }
  async validate(username: string, password: string) {
    const user = await this.authService.validateUser(username, password);
    if (!user) throw new UnauthorizedException();
    return user;
  }
}
```

---

### Q312. What is IP Whitelisting?

**Answer:** Restrict access to specific IP addresses.

```typescript
@Injectable()
export class IpWhitelistGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const ip = context.switchToHttp().getRequest().ip;
    const whitelist = ['127.0.0.1', '10.0.0.1'];
    if (!whitelist.includes(ip)) throw new ForbiddenException('IP not allowed');
    return true;
  }
}
```

---

### Q313. What is Request signing?

**Answer:** Verify request integrity using HMAC signatures.

```typescript
@Injectable()
export class SignatureGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const req = context.switchToHttp().getRequest();
    const signature = req.headers['x-signature'];
    const expected = crypto.createHmac('sha256', SECRET).update(JSON.stringify(req.body)).digest('hex');
    return signature === expected;
  }
}
```

---

### Q314. What is `@nestjs/passport` Auth0 integration?

**Answer:** Use Auth0 as identity provider.

```typescript
@Injectable()
export class Auth0Strategy extends PassportStrategy(Strategy, 'auth0') {
  constructor() {
    super({
      domain: 'your-tenant.auth0.com',
      clientID: process.env.AUTH0_CLIENT_ID,
      clientSecret: process.env.AUTH0_CLIENT_SECRET,
      callbackURL: '/auth/callback',
    });
  }
}
```

---

### Q315. What is Encryption at rest for sensitive fields?

**Answer:** Encrypt sensitive data before storing in database.

```typescript
@Column({
  transformer: {
    to: (value: string) => encrypt(value, process.env.ENCRYPTION_KEY),
    from: (value: string) => decrypt(value, process.env.ENCRYPTION_KEY),
  },
})
creditCardNumber: string;
```

---

### Q316. What is `@nestjs/passport` GitHub OAuth?

**Answer:** GitHub social login integration.

```typescript
@Injectable()
export class GithubStrategy extends PassportStrategy(Strategy, 'github') {
  constructor() {
    super({
      clientID: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
      callbackURL: 'http://localhost:3000/auth/github/callback',
      scope: ['user:email'],
    });
  }
  async validate(accessToken: string, refreshToken: string, profile: any) {
    return { githubId: profile.id, username: profile.username };
  }
}
```

---

### Q317. What is Security Headers validation?

**Answer:** Validate required security headers on incoming requests.

```typescript
@Injectable()
export class SecurityHeadersGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const headers = context.switchToHttp().getRequest().headers;
    if (!headers['x-request-id']) throw new BadRequestException('Missing x-request-id');
    return true;
  }
}
```

---

### Q318. What is `@nestjs/passport` magic link auth?

**Answer:** Passwordless authentication via email links.

```typescript
async sendMagicLink(email: string) {
  const token = crypto.randomBytes(32).toString('hex');
  await this.cache.set(`magic:${token}`, email, 900000); // 15 min
  await this.emailService.send(email, `Login: ${process.env.APP_URL}/auth/verify?token=${token}`);
}

async verifyMagicLink(token: string) {
  const email = await this.cache.get(`magic:${token}`);
  if (!email) throw new UnauthorizedException('Invalid or expired link');
  await this.cache.del(`magic:${token}`);
  return this.generateTokens(await this.usersService.findByEmail(email));
}
```

---

### Q319. What is `@nestjs/passport` device fingerprinting?

**Answer:** Track and validate device fingerprints for security.

```typescript
async login(user: User, deviceFingerprint: string) {
  const knownDevices = user.knownDevices || [];
  if (!knownDevices.includes(deviceFingerprint)) {
    await this.emailService.send(user.email, 'New device login detected');
    knownDevices.push(deviceFingerprint);
    await this.usersService.update(user.id, { knownDevices });
  }
  return this.generateTokens(user);
}
```

---

### Q320. What is Secrets management in NestJS?

**Answer:** Never hardcode secrets; use environment variables or secret managers.

```typescript
// Use AWS Secrets Manager, HashiCorp Vault, or ConfigModule
ConfigModule.forRoot({ isGlobal: true });

@Injectable()
export class SecretsService {
  constructor(private config: ConfigService) {}
  getDatabaseUrl() { return this.config.getOrThrow('DATABASE_URL'); }
}
```

---

### Q321. What is `@nestjs/passport` WebAuthn/FIDO2?

**Answer:** Passwordless authentication using hardware security keys.

```typescript
async registerWebAuthn(userId: string) {
  const options = await this.webauthn.generateRegistrationOptions({ userID: userId });
  await this.cache.set(`webauthn:${userId}`, options.challenge, 300000);
  return options;
}
```

---

### Q322. What is OWASP Top 10 protection in NestJS?

**Answer:** Address common vulnerabilities: injection, broken auth, XSS, CSRF, etc. using guards, pipes, helmet, and validation.

```typescript
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
app.use(helmet());
app.enableCors({ origin: allowedOrigins });
{ provide: APP_GUARD, useClass: ThrottlerGuard }
```

---

### Q323. What is `@nestjs/passport` client credentials flow?

**Answer:** Machine-to-machine OAuth2 authentication.

```typescript
@Injectable()
export class ClientCredentialsStrategy extends PassportStrategy(Strategy, 'client-credentials') {
  constructor() {
    super({ tokenURL: 'https://auth.example.com/token', clientID: 'client-id', clientSecret: 'secret' });
  }
}
```

---

### Q324. What is Security audit logging?

**Answer:** Log all security-relevant events to immutable audit store.

```typescript
@Injectable()
export class AuditService {
  log(event: { action: string; userId: string; resource: string; ip: string }) {
    return this.auditRepo.save({ ...event, timestamp: new Date() });
  }
}
```

---

### Q325. What is `@nestjs/passport` password reset flow?

**Answer:** Secure password reset with time-limited tokens.

```typescript
async requestPasswordReset(email: string) {
  const user = await this.usersService.findByEmail(email);
  if (!user) return; // don't reveal if email exists
  const token = crypto.randomBytes(32).toString('hex');
  await this.cache.set(`reset:${token}`, user.id, 3600000);
  await this.emailService.sendResetLink(email, token);
}

async resetPassword(token: string, newPassword: string) {
  const userId = await this.cache.get(`reset:${token}`);
  if (!userId) throw new BadRequestException('Invalid or expired token');
  await this.usersService.updatePassword(userId, await bcrypt.hash(newPassword, 12));
  await this.cache.del(`reset:${token}`);
}
```

---

### Q326. What is `@nestjs/passport` email verification?

**Answer:** Verify user email before granting full access.

```typescript
async register(dto: RegisterDto) {
  const user = await this.usersService.create({ ...dto, isVerified: false });
  const token = this.jwtService.sign({ sub: user.id, type: 'verify' }, { expiresIn: '24h' });
  await this.emailService.sendVerification(user.email, token);
  return { message: 'Check your email to verify account' };
}
```

---

### Q327. What is `@nestjs/passport` impersonation?

**Answer:** Admin ability to act as another user for support.

```typescript
@Roles('admin')
@Post('impersonate/:userId')
@UseGuards(JwtAuthGuard, RolesGuard)
impersonate(@Param('userId') userId: string, @CurrentUser() admin: User) {
  this.auditService.log({ action: 'IMPERSONATE', adminId: admin.id, targetUserId: userId });
  return this.authService.generateTokens(await this.usersService.findOne(userId));
}
```

---

### Q328. What is `@nestjs/passport` session fixation prevention?

**Answer:** Regenerate session ID after login.

```typescript
async login(req: Request, user: User) {
  return new Promise((resolve, reject) => {
    req.login(user, (err) => {
      if (err) return reject(err);
      req.session.regenerate((err) => {
        if (err) return reject(err);
        resolve(this.generateTokens(user));
      });
    });
  });
}
```

---

### Q329. What is `@nestjs/passport` mTLS authentication?

**Answer:** Mutual TLS for service-to-service authentication.

```typescript
// main.ts with HTTPS and client cert verification
const httpsOptions = {
  key: fs.readFileSync('server-key.pem'),
  cert: fs.readFileSync('server-cert.pem'),
  ca: fs.readFileSync('ca-cert.pem'),
  requestCert: true,
  rejectUnauthorized: true,
};
const app = await NestFactory.create(AppModule, { httpsOptions });
```

---

### Q330. What is Security response headers interceptor?

**Answer:** Add security headers to every response.

```typescript
@Injectable()
export class SecurityHeadersInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    const res = context.switchToHttp().getResponse();
    res.setHeader('X-Content-Type-Options', 'nosniff');
    res.setHeader('X-Frame-Options', 'DENY');
    res.setHeader('X-XSS-Protection', '1; mode=block');
    return next.handle();
  }
}
```

---

### Q331. What is `@nestjs/passport` biometric auth integration?

**Answer:** Integrate mobile biometric auth via signed challenges.

```typescript
async verifyBiometric(userId: string, signedChallenge: string) {
  const challenge = await this.cache.get(`bio:${userId}`);
  const publicKey = await this.usersService.getPublicKey(userId);
  const valid = crypto.verify('sha256', Buffer.from(challenge), publicKey, Buffer.from(signedChallenge, 'base64'));
  if (!valid) throw new UnauthorizedException();
  return this.generateTokens(await this.usersService.findOne(userId));
}
```

---

### Q332. What is `@nestjs/passport` scope-based OAuth?

**Answer:** Restrict API access based on OAuth scopes.

```typescript
export const Scopes = (...scopes: string[]) => SetMetadata('scopes', scopes);

@Scopes('read:users', 'write:users')
@UseGuards(JwtAuthGuard, ScopesGuard)
@Get() findAll() {}
```

---

### Q333. What is `@nestjs/passport` PKCE flow?

**Answer:** Proof Key for Code Exchange for mobile/SPA OAuth security.

```typescript
@Get('authorize')
authorize(@Query('code_challenge') challenge: string) {
  // Store challenge, redirect to IdP
}

@Post('token')
async token(@Body() body: { code: string; code_verifier: string }) {
  const challenge = createHash('sha256').update(body.code_verifier).digest('base64url');
  // Verify challenge matches stored value
}
```

---

### Q334. What is `@nestjs/passport` webhook signature verification?

**Answer:** Verify incoming webhook signatures (Stripe, GitHub, etc.).

```typescript
@Injectable()
export class StripeWebhookGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const req = context.switchToHttp().getRequest();
    const sig = req.headers['stripe-signature'];
    try {
      stripe.webhooks.constructEvent(req.rawBody, sig, process.env.STRIPE_WEBHOOK_SECRET);
      return true;
    } catch { throw new BadRequestException('Invalid signature'); }
  }
}
```

---

### Q335. What is `@nestjs/passport` zero-trust architecture?

**Answer:** Verify every request regardless of network location.

```typescript
@Module({
  providers: [
    { provide: APP_GUARD, useClass: JwtAuthGuard },
    { provide: APP_GUARD, useClass: RolesGuard },
    { provide: APP_GUARD, useClass: ThrottlerGuard },
  ],
})
export class AppModule {}
```

---

### Q336. What is `@nestjs/passport` secrets rotation?

**Answer:** Support multiple JWT secrets during rotation period.

```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKeyProvider: (req, rawJwtToken, done) => {
        const secrets = [config.get('JWT_SECRET'), config.get('JWT_SECRET_OLD')];
        for (const secret of secrets) {
          try { jwt.verify(rawJwtToken, secret); return done(null, secret); } catch {}
        }
        done(new UnauthorizedException());
      },
    });
  }
}
```

---

### Q337. What is `@nestjs/passport` CAPTCHA integration?

**Answer:** Prevent bot attacks on login/register endpoints.

```typescript
@Post('register')
async register(@Body() dto: RegisterDto) {
  const valid = await this.recaptchaService.verify(dto.captchaToken);
  if (!valid) throw new BadRequestException('Invalid CAPTCHA');
  return this.authService.register(dto);
}
```

---

### Q338. What is `@nestjs/passport` honeypot field?

**Answer:** Hidden form field to catch bots.

```typescript
export class ContactDto {
  @IsString() name: string;
  @IsEmail() email: string;
  @IsOptional() @IsEmpty({ message: 'Bot detected' }) website?: string; // honeypot
}
```

---

### Q339. What is `@nestjs/passport` security.txt?

**Answer:** Provide security contact information for researchers.

```typescript
@Controller('.well-known')
export class WellKnownController {
  @Get('security.txt')
  securityTxt() {
    return `Contact: security@example.com\nExpires: 2027-01-01T00:00:00.000Z`;
  }
}
```

---

### Q340. What is `@nestjs/passport` dependency vulnerability scanning?

**Answer:** Regularly audit npm dependencies for known vulnerabilities.

```bash
npm audit
npm audit fix
npx snyk test
```

---

### Q341. What is `@nestjs/passport` secure file download?

**Answer:** Validate authorization before serving files.

```typescript
@Get('files/:id')
@UseGuards(JwtAuthGuard)
async downloadFile(@Param('id') id: string, @CurrentUser() user: User, @Res() res: Response) {
  const file = await this.filesService.findOne(id);
  if (file.ownerId !== user.id && !user.roles.includes('admin')) {
    throw new ForbiddenException();
  }
  return res.sendFile(file.path);
}
```

---

### Q342. What is `@nestjs/passport` log sanitization?

**Answer:** Remove sensitive data from logs.

```typescript
@Injectable()
export class SanitizedLogger extends ConsoleLogger {
  log(message: any, context?: string) {
    const sanitized = typeof message === 'string'
      ? message.replace(/password=\S+/g, 'password=***').replace(/Bearer \S+/g, 'Bearer ***')
      : message;
    super.log(sanitized, context);
  }
}
```

---

### Q343. What is `@nestjs/passport` timing attack prevention?

**Answer:** Use constant-time comparison for secrets.

```typescript
import { timingSafeEqual } from 'crypto';

validateApiKey(provided: string, stored: string): boolean {
  if (provided.length !== stored.length) return false;
  return timingSafeEqual(Buffer.from(provided), Buffer.from(stored));
}
```

---

### Q344. What is `@nestjs/passport` SSRF prevention?

**Answer:** Validate URLs before making server-side requests.

```typescript
async fetchExternalUrl(url: string) {
  const parsed = new URL(url);
  const blocked = ['localhost', '127.0.0.1', '0.0.0.0', '169.254.169.254'];
  if (blocked.includes(parsed.hostname)) throw new BadRequestException('Invalid URL');
  return this.httpService.get(url);
}
```

---

### Q345. What is `@nestjs/passport` XML External Entity (XXE) prevention?

**Answer:** Disable external entity processing when parsing XML.

```typescript
import { parseString } from 'xml2js';
parseString(xml, { explicitRoot: false, xmlns: false }, callback);
// Never use libxmljs with default settings for untrusted XML
```

---

### Q346. What is `@nestjs/passport` path traversal prevention?

**Answer:** Sanitize file paths to prevent directory traversal.

```typescript
import { join, normalize } from 'path';

getSafePath(filename: string): string {
  const safe = normalize(filename).replace(/^(\.\.(\/|\\|$))+/, '');
  const fullPath = join(this.uploadDir, safe);
  if (!fullPath.startsWith(this.uploadDir)) throw new BadRequestException('Invalid path');
  return fullPath;
}
```

---

### Q347. What is `@nestjs/passport` NoSQL injection prevention?

**Answer:** Validate and sanitize MongoDB query inputs.

```typescript
// Dangerous
this.userModel.find({ email: req.body.email }); // if email is { $gt: '' }

// Safe - validate with class-validator
export class FindUserDto {
  @IsEmail() email: string;
}
```

---

### Q348. What is `@nestjs/passport` secure random token generation?

**Answer:** Use crypto.randomBytes instead of Math.random.

```typescript
import { randomBytes } from 'crypto';

generateToken(): string {
  return randomBytes(32).toString('hex');
}
```

---

### Q349. What is `@nestjs/passport` principle of least privilege?

**Answer:** Grant minimum permissions needed for each role/service.

```typescript
@Roles('editor')
@Patch(':id')
update(@Param('id') id: string, @Body() dto: UpdatePostDto, @CurrentUser() user: User) {
  const post = await this.postsService.findOne(id);
  if (post.authorId !== user.id) throw new ForbiddenException();
  return this.postsService.update(id, dto);
}
```

---

### Q350. What is Defense in depth in NestJS apps?

**Answer:** Layer multiple security controls: validation, auth, rate limiting, encryption, logging.

```typescript
// Layer 1: Validation
app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
// Layer 2: Authentication
{ provide: APP_GUARD, useClass: JwtAuthGuard }
// Layer 3: Authorization
{ provide: APP_GUARD, useClass: RolesGuard }
// Layer 4: Rate limiting
{ provide: APP_GUARD, useClass: ThrottlerGuard }
// Layer 5: Security headers
app.use(helmet());
```

---

## Part 5: Advanced Features

### Q351. What is Custom Dynamic Module pattern?

**Answer:** Create configurable modules with static factory methods.

```typescript
@Module({})
export class MailModule {
  static forRoot(options: MailOptions): DynamicModule {
    return {
      module: MailModule,
      providers: [{ provide: 'MAIL_OPTIONS', useValue: options }, MailService],
      exports: [MailService],
    };
  }
}
```

---

### Q352. What is `@nestjs/platform-socket.io`?

**Answer:** Socket.IO adapter for WebSocket gateways.

```typescript
const app = await NestFactory.create(AppModule);
app.useWebSocketAdapter(new IoAdapter(app));
```

---

### Q353. What is WsGuard for WebSockets?

**Answer:** Apply guards to WebSocket handlers.

```typescript
@UseGuards(WsJwtGuard)
@SubscribeMessage('events')
handleEvent(@ConnectedSocket() client: Socket) {}
```

---

### Q354. What is `@MessageBody()` with validation in WebSockets?

**Answer:** Validate WebSocket message payloads with pipes.

```typescript
@SubscribeMessage('createRoom')
@UsePipes(new ValidationPipe())
createRoom(@MessageBody() dto: CreateRoomDto) {
  return this.roomsService.create(dto);
}
```

---

### Q355. What is WebSocket Gateway authentication?

**Answer:** Authenticate WebSocket connections via JWT in handshake.

```typescript
@WebSocketGateway({ cors: true })
export class EventsGateway implements OnGatewayConnection {
  handleConnection(client: Socket) {
    const token = client.handshake.auth.token;
    try {
      const payload = this.jwtService.verify(token);
      client.data.user = payload;
    } catch {
      client.disconnect();
    }
  }
}
```

---

### Q356. What is GraphQL DataLoader?

**Answer:** Batch and cache database queries to solve N+1 in GraphQL.

```typescript
@Injectable({ scope: Scope.REQUEST })
export class UsersLoader {
  private loader = new DataLoader(async (ids: number[]) => {
    const users = await this.usersService.findByIds(ids);
    return ids.map(id => users.find(u => u.id === id));
  });
  load(id: number) { return this.loader.load(id); }
}
```

---

### Q357. What is GraphQL Federation?

**Answer:** Compose multiple GraphQL services into one supergraph.

```typescript
GraphQLModule.forRoot<ApolloFederationDriverConfig>({
  driver: ApolloFederationDriver,
  autoSchemaFile: { federation: 2 },
});
```

---

### Q358. What is `@nestjs/graphql` field middleware?

**Answer:** Intercept field resolution in GraphQL.

```typescript
@Field(() => String, { middleware: [loggerMiddleware] })
email: string;

const loggerMiddleware: FieldMiddleware = async (ctx, next) => {
  console.log(`Resolving ${ctx.info.fieldName}`);
  return next();
};
```

---

### Q359. What is GraphQL complexity analysis?

**Answer:** Prevent expensive queries by analyzing complexity.

```typescript
GraphQLModule.forRoot({
  validationRules: [depthLimit(5), createComplexityLimitRule(1000)],
});
```

---

### Q360. What is `@nestjs/graphql` custom scalar?

**Answer:** Define custom GraphQL scalar types.

```typescript
@Scalar('Date', () => Date)
export class DateScalar implements CustomScalar<number, Date> {
  parseValue(value: number): Date { return new Date(value); }
  serialize(value: Date): number { return value.getTime(); }
  parseLiteral(ast: ValueNode): Date {
    if (ast.kind === Kind.INT) return new Date(parseInt(ast.value, 10));
    return null;
  }
}
```

---

### Q361. What is NATS transport in microservices?

**Answer:** Lightweight messaging system for microservices.

```typescript
app.connectMicroservice({
  transport: Transport.NATS,
  options: { servers: ['nats://localhost:4222'] },
});
```

---

### Q362. What is MQTT transport?

**Answer:** IoT-friendly pub/sub messaging protocol.

```typescript
app.connectMicroservice({
  transport: Transport.MQTT,
  options: { url: 'mqtt://localhost:1883' },
});
```

---

### Q363. What is Redis transport for microservices?

**Answer:** Use Redis pub/sub for inter-service communication.

```typescript
app.connectMicroservice({
  transport: Transport.REDIS,
  options: { host: 'localhost', port: 6379 },
});
```

---

### Q364. What is Request-Response vs Event patterns?

**Answer:** `@MessagePattern` expects a response; `@EventPattern` is fire-and-forget.

```typescript
@MessagePattern({ cmd: 'get_user' })
getUser(@Payload() data: { id: number }) { return this.service.findOne(data.id); }

@EventPattern('user_created')
onUserCreated(@Payload() data: UserCreatedEvent) { this.notify(data); }
```

---

### Q365. What is `@nestjs/microservices` exception filters?

**Answer:** Handle exceptions in microservice context.

```typescript
@Catch(RpcException)
export class RpcExceptionFilter implements RpcExceptionFilter<RpcException> {
  catch(exception: RpcException, host: ArgumentsHost) {
    return throwError(() => exception.getError());
  }
}
```

---

### Q366. What is Custom Transport strategy?

**Answer:** Implement custom microservice transport.

```typescript
class CustomTransportServer extends Server implements CustomTransportStrategy {
  listen(callback: () => void) { /* setup listener */ callback(); }
  close() { /* cleanup */ }
}
```

---

### Q367. What is `@nestjs/bull` job scheduling?

**Answer:** Schedule delayed and recurring background jobs.

```typescript
await this.emailQueue.add('reminder', { userId: 1 }, {
  delay: 24 * 60 * 60 * 1000, // 24 hours
  repeat: { cron: '0 9 * * 1' }, // every Monday 9am
});
```

---

### Q368. What is `@nestjs/bull` job events?

**Answer:** Listen to job lifecycle events.

```typescript
@OnQueueActive()
onActive(job: Job) { console.log(`Processing job ${job.id}`); }

@OnQueueCompleted()
onCompleted(job: Job) { console.log(`Job ${job.id} completed`); }

@OnQueueFailed()
onFailed(job: Job, err: Error) { console.error(`Job ${job.id} failed:`, err); }
```

---

### Q369. What is `@nestjs/bull` flow producer?

**Answer:** Create job dependency flows (parent-child jobs).

```typescript
const flow = await this.flowProducer.add({
  name: 'process-order',
  queueName: 'orders',
  children: [
    { name: 'validate-payment', queueName: 'payments', data: { orderId: 1 } },
    { name: 'update-inventory', queueName: 'inventory', data: { orderId: 1 } },
  ],
});
```

---

### Q370. What is `@nestjs/cache-manager` Redis store?

**Answer:** Use Redis as cache backend for distributed caching.

```typescript
import { redisStore } from 'cache-manager-redis-yet';

CacheModule.registerAsync({
  useFactory: async () => ({
    store: await redisStore({ socket: { host: 'localhost', port: 6379 } }),
    ttl: 60000,
  }),
});
```

---

### Q371. What is Cache invalidation strategy?

**Answer:** Invalidate cache when underlying data changes.

```typescript
async updateUser(id: number, dto: UpdateUserDto) {
  const user = await this.repo.save({ id, ...dto });
  await this.cache.del(`user:${id}`);
  await this.cache.del('users:all');
  return user;
}
```

---

### Q372. What is `@nestjs/schedule` dynamic cron?

**Answer:** Create cron jobs programmatically at runtime.

```typescript
constructor(private scheduler: SchedulerRegistry) {}

addDynamicCron(name: string, cronExpression: string) {
  const job = new CronJob(cronExpression, () => this.handleJob(name));
  this.scheduler.addCronJob(name, job);
  job.start();
}
```

---

### Q373. What is `@nestjs/schedule` timezone support?

**Answer:** Run cron jobs in a specific timezone.

```typescript
@Cron('0 9 * * *', { timeZone: 'America/New_York' })
sendMorningReport() { this.reportService.generate(); }
```

---

### Q374. What is Server-Sent Events (SSE)?

**Answer:** Stream real-time updates to clients over HTTP.

```typescript
@Sse('stream')
stream(): Observable<MessageEvent> {
  return interval(1000).pipe(map(n => ({ data: { count: n } })));
}
```

---

### Q375. What is Raw Body parsing for webhooks?

**Answer:** Preserve raw body for signature verification.

```typescript
const app = await NestFactory.create(AppModule, { rawBody: true });
```

---

### Q376. What is Compression middleware?

**Answer:** Compress HTTP responses for better performance.

```typescript
import compression from 'compression';
app.use(compression());
```

---

### Q377. What is Fastify performance benefits?

**Answer:** Fastify is faster than Express with lower overhead.

```typescript
const app = await NestFactory.create(AppModule, new FastifyAdapter({ logger: true }));
```

---

### Q378. What is Custom Logger with Pino?

**Answer:** Replace default logger with structured logging.

```typescript
@Injectable()
export class PinoLogger implements LoggerService {
  private logger = pino();
  log(msg: string) { this.logger.info(msg); }
  error(msg: string, trace: string) { this.logger.error({ trace }, msg); }
}
app.useLogger(app.get(PinoLogger));
```

---

### Q379. What is Correlation ID middleware?

**Answer:** Track requests across services with unique IDs.

```typescript
use(req: Request, res: Response, next: NextFunction) {
  req['correlationId'] = req.headers['x-correlation-id'] || randomUUID();
  res.setHeader('x-correlation-id', req['correlationId']);
  next();
}
```

---

### Q380. What is Circuit Breaker pattern?

**Answer:** Prevent cascading failures by stopping calls to failing services.

```typescript
async call<T>(fn: () => Promise<T>): Promise<T> {
  if (this.isOpen) throw new ServiceUnavailableException('Circuit open');
  try { return await fn(); } catch (err) { if (++this.failures >= 5) this.isOpen = true; throw err; }
}
```

---

### Q381. What is Graceful shutdown?

**Answer:** Clean up resources before app termination.

```typescript
app.enableShutdownHooks();

@Injectable()
export class AppService implements OnApplicationShutdown {
  onApplicationShutdown(signal: string) { this.closeConnections(); }
}
```

---

### Q382. What is Feature Flags?

**Answer:** Toggle features at runtime without redeployment.

```typescript
isEnabled(feature: string) {
  return this.config.get(`FEATURE_${feature.toUpperCase()}`) === 'true';
}
```

---

### Q383. What is `@nestjs/cqrs` Command Bus?

**Answer:** Dispatch commands to their handlers.

```typescript
const user = await this.commandBus.execute(new CreateUserCommand(dto.email, dto.name));
```

---

### Q384. What is `@nestjs/cqrs` Event Bus?

**Answer:** Publish domain events to event handlers.

```typescript
this.eventBus.publish(new UserRegisteredEvent(user.id, user.email));
```

---

### Q385. What is GraphQL Federation?

**Answer:** Compose multiple GraphQL services into one supergraph.

```typescript
GraphQLModule.forRoot<ApolloFederationDriverConfig>({
  driver: ApolloFederationDriver,
  autoSchemaFile: { federation: 2 },
});
```

---

### Q386. What is GraphQL DataLoader?

**Answer:** Batch and cache database queries to solve N+1 problem.

```typescript
private loader = new DataLoader(async (ids: number[]) => {
  const users = await this.service.findByIds(ids);
  return ids.map(id => users.find(u => u.id === id));
});
```

---

### Q387. What is GraphQL custom scalar?

**Answer:** Define custom GraphQL scalar types.

```typescript
@Scalar('Date', () => Date)
export class DateScalar implements CustomScalar<number, Date> {
  parseValue(value: number) { return new Date(value); }
  serialize(value: Date) { return value.getTime(); }
}
```

---

### Q388. What is NATS microservice transport?

**Answer:** Lightweight messaging for microservices.

```typescript
app.connectMicroservice({ transport: Transport.NATS, options: { servers: ['nats://localhost:4222'] } });
```

---

### Q389. What is MQTT microservice transport?

**Answer:** IoT-friendly pub/sub messaging.

```typescript
app.connectMicroservice({ transport: Transport.MQTT, options: { url: 'mqtt://localhost:1883' } });
```

---

### Q390. What is `@nestjs/bull` job scheduling?

**Answer:** Schedule delayed and recurring background jobs.

```typescript
await this.queue.add('reminder', { userId: 1 }, { delay: 86400000, repeat: { cron: '0 9 * * 1' } });
```

---

### Q391. What is `@nestjs/bull` flow producer?

**Answer:** Create job dependency flows.

```typescript
await this.flowProducer.add({
  name: 'process-order', queueName: 'orders',
  children: [{ name: 'validate-payment', queueName: 'payments', data: { orderId: 1 } }],
});
```

---

### Q392. What is Hot Module Replacement (HMR)?

**Answer:** Reload modules without full restart during development.

```typescript
if (module.hot) { module.hot.accept(); module.hot.dispose(() => app.close()); }
```

---

### Q393. What is NestJS Monorepo?

**Answer:** Manage multiple apps/libraries in one repository.

```bash
nest new my-monorepo --monorepo
nest generate app api
nest generate library shared
```

---

### Q394. What is `nestjs-cls` request context?

**Answer:** AsyncLocalStorage-based request context propagation.

```typescript
ClsModule.forRoot({ global: true, middleware: { mount: true } });
getTenantId() { return this.cls.get('tenantId'); }
```

---

### Q395. What is Elasticsearch integration?

**Answer:** Full-text search with `@nestjs/elasticsearch`.

```typescript
return this.es.search({ index: 'products', query: { match: { title: query } } });
```

---

### Q396. What is Stripe payment integration?

**Answer:** Process payments using Stripe SDK.

```typescript
async createPaymentIntent(amount: number) {
  return this.stripe.paymentIntents.create({ amount, currency: 'usd' });
}
```

---

### Q397. What is `@nestjs-modules/mailer`?

**Answer:** Email module with template support.

```typescript
MailerModule.forRoot({
  transport: { host: 'smtp.gmail.com', auth: { user: '...', pass: '...' } },
  template: { dir: join(__dirname, 'templates'), adapter: new HandlebarsAdapter() },
});
```

---

### Q398. What is AWS S3 file storage?

**Answer:** Upload files to S3 from NestJS services.

```typescript
await this.s3.send(new PutObjectCommand({ Bucket: 'my-bucket', Key: key, Body: body }));
```

---

### Q399. What is Prometheus metrics?

**Answer:** Expose application metrics for monitoring.

```typescript
PrometheusModule.register();
makeCounterProvider({ name: 'http_requests_total', help: 'Total HTTP requests' });
```

---

### Q400. What is OpenTelemetry tracing?

**Answer:** Distributed tracing across NestJS services.

```typescript
const sdk = new NodeSDK({ traceExporter: new OTLPTraceExporter() });
sdk.start();
```

---

### Q401. What is Idempotency key pattern?

**Answer:** Prevent duplicate processing of requests.

```typescript
const cached = await this.cache.get(`idempotency:${key}`);
if (cached) return cached;
const result = await this.process(dto);
await this.cache.set(`idempotency:${key}`, result, 86400000);
```

---

### Q402. What is BFF (Backend for Frontend) pattern?

**Answer:** Dedicated NestJS API per frontend client.

```typescript
// apps/mobile-api - minimal data
// apps/web-api - full data
// apps/admin-api - admin features
```

---

### Q403. What is Strangler Fig pattern?

**Answer:** Gradually migrate legacy API to NestJS.

```typescript
@All('api/v1/*')
proxyToLegacy(@Req() req, @Res() res) {
  return this.proxyService.forward(req, res, 'http://legacy-api:8080');
}
```

---

### Q404. What is NestJS Docker deployment?

**Answer:** Containerize NestJS for production deployment.

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app && COPY . . && RUN npm ci && npm run build
FROM node:20-alpine
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/main"]
```

---

### Q405. What is Kubernetes deployment for NestJS?

**Answer:** Deploy NestJS apps to Kubernetes clusters.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nestjs-api
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: api
        image: my-nestjs-app:latest
        ports: [{ containerPort: 3000 }]
        livenessProbe:
          httpGet: { path: /health, port: 3000 }
```

---

### Q406. What is CI/CD for NestJS?

**Answer:** Automate testing and deployment pipelines.

```yaml
- run: npm ci && npm run lint && npm run test && npm run test:e2e && npm run build
- run: docker build -t my-app .
```

---

### Q407. What is Environment-specific configuration?

**Answer:** Different configs for dev, staging, production.

```typescript
ConfigModule.forRoot({ envFilePath: `.env.${process.env.NODE_ENV}`, isGlobal: true });
```

---

### Q408. What is PM2 process manager?

**Answer:** Manage NestJS processes in production with clustering.

```javascript
module.exports = { apps: [{ name: 'api', script: 'dist/main.js', instances: 'max', exec_mode: 'cluster' }] };
```

---

### Q409. What is NestJS with Nginx reverse proxy?

**Answer:** Nginx as reverse proxy for NestJS apps.

```nginx
upstream nestjs { server 127.0.0.1:3000; }
server { listen 80; location /api { proxy_pass http://nestjs; } }
```

---

### Q410. What is Load balancing NestJS instances?

**Answer:** Distribute traffic across multiple NestJS instances using PM2 cluster or Kubernetes replicas.

```typescript
// Use Redis adapter for Socket.IO session stickiness across instances
```

---

### Q411. What is `@nestjs/typeorm` custom repository?

**Answer:** Register custom repositories with extended query methods.

```typescript
@Injectable()
export class UserRepository extends Repository<User> {
  findByEmail(email: string) {
    return this.createQueryBuilder('user').where('user.email = :email', { email }).getOne();
  }
}
```

---

### Q412. What is Elasticsearch full-text search?

**Answer:** Integrate Elasticsearch for advanced search capabilities.

```typescript
@Injectable()
export class SearchService {
  constructor(private es: ElasticsearchService) {}
  async search(query: string) {
    return this.es.search({ index: 'products', query: { match: { title: query } } });
  }
}
```

---

### Q413. What is Mongoose discriminators?

**Answer:** Single collection inheritance in MongoDB.

```typescript
@Schema() export class Event { @Prop({ enum: ['click', 'scroll'] }) type: string; }
export const ClickSchema = SchemaFactory.createForClass(ClickEvent);
EventSchema.discriminator('click', ClickSchema);
```

---

### Q414. What is Webhook delivery system?

**Answer:** Send webhooks to external services on domain events.

```typescript
@OnEvent('order.completed')
async deliverWebhooks(event: OrderCompletedEvent) {
  const subs = await this.webhookService.findByEvent('order.completed');
  for (const sub of subs) await this.queue.add('deliver', { url: sub.url, payload: event });
}
```

---

### Q415. What is Retry with exponential backoff?

**Answer:** Retry failed operations with increasing delays.

```typescript
async retryWithBackoff<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try { return await fn(); } catch (err) {
      if (i === maxRetries - 1) throw err;
      await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
    }
  }
}
```

---

### Q416. What is `@nestjs/terminus` custom health indicator?

**Answer:** Create custom health checks for external dependencies.

```typescript
@Injectable()
export class RedisHealthIndicator extends HealthIndicator {
  async isHealthy(key: string) {
    try { await this.cache.set('health', 'ok', 1000); return this.getStatus(key, true); }
    catch { return this.getStatus(key, false); }
  }
}
```

---

### Q417. What is `@nestjs/graphql` code-first input types?

**Answer:** Define GraphQL input types with decorators.

```typescript
@InputType()
export class CreateUserInput {
  @Field() email: string;
  @Field() name: string;
  @Field({ nullable: true }) bio?: string;
}
```

---

### Q418. What is `@nestjs/graphql` union types?

**Answer:** GraphQL union of multiple object types.

```typescript
export const SearchResult = createUnionType({
  name: 'SearchResult',
  types: () => [User, Post, Comment] as const,
  resolveType(value) { if (value.email) return User; return Post; },
});
```

---

### Q419. What is Custom Decorator composition?

**Answer:** Combine multiple decorators into reusable composites.

```typescript
export function ApiAuth(...roles: string[]) {
  return applyDecorators(ApiBearerAuth(), Roles(...roles), UseGuards(JwtAuthGuard, RolesGuard));
}
@ApiAuth('admin') @Get('admin/users') getAdminUsers() {}
```

---

### Q420. What is `@nestjs/mapped-types` with Swagger?

**Answer:** Combine mapped types with Swagger decorators.

```typescript
import { PartialType } from '@nestjs/swagger';
export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

---

### Q421. What is ETag HTTP caching?

**Answer:** HTTP caching with ETag headers for conditional requests.

```typescript
const etag = createHash('md5').update(JSON.stringify(user)).digest('hex');
if (req.headers['if-none-match'] === etag) return res.status(304).send();
res.setHeader('ETag', etag);
return res.json(user);
```

---

### Q422. What is Request deduplication?

**Answer:** Prevent duplicate concurrent requests for the same resource.

```typescript
private pending = new Map<string, Promise<any>>();
async findOne(id: string) {
  const key = `user:${id}`;
  if (this.pending.has(key)) return this.pending.get(key);
  const p = this.repo.findOne({ where: { id } }).finally(() => this.pending.delete(key));
  this.pending.set(key, p);
  return p;
}
```

---

### Q423. What is Bulkhead pattern?

**Answer:** Isolate resources to prevent total system failure.

```typescript
BullModule.registerQueue({ name: 'critical' }, { limiter: { max: 100, duration: 1000 } });
BullModule.registerQueue({ name: 'background' }, { limiter: { max: 10, duration: 1000 } });
```

---

### Q424. What is `@nestjs/axios` retry logic?

**Answer:** Retry failed HTTP requests with RxJS operators.

```typescript
fetchWithRetry(url: string) {
  return this.http.get(url).pipe(retry({ count: 3, delay: 1000 }));
}
```

---

### Q425. What is GraphQL subscription with Redis PubSub?

**Answer:** Scale GraphQL subscriptions across multiple server instances.

```typescript
const pubSub = new RedisPubSub({ connection: { host: 'localhost', port: 6379 } });
@Subscription(() => Comment) commentAdded() { return pubSub.asyncIterator('COMMENT_ADDED'); }
```

---

### Q426. What is `@nestjs/platform-ws` adapter?

**Answer:** Native WebSocket adapter without Socket.IO overhead.

```typescript
import { WsAdapter } from '@nestjs/platform-ws';
app.useWebSocketAdapter(new WsAdapter(app));
```

---

### Q427. What is `@nestjs/cli` webpack configuration?

**Answer:** Customize webpack build for NestJS applications.

```javascript
module.exports = (options, webpack) => ({
  ...options,
  plugins: [...options.plugins, new webpack.IgnorePlugin({ resourceRegExp: /^pg-native$/ })],
});
```

---

### Q428. What is `@nestjs/sequelize` model hooks?

**Answer:** Sequelize lifecycle hooks for model events.

```typescript
@Table
export class User extends Model {
  @BeforeCreate
  static hashPassword(instance: User) { instance.password = bcrypt.hashSync(instance.password, 10); }
}
```

---

### Q429. What is API versioning with custom header?

**Answer:** Version API using custom headers instead of URL path.

```typescript
app.enableVersioning({ type: VersioningType.HEADER, header: 'X-API-Version' });
@Version('2') @Get('users') findAllV2() { return this.service.findAllV2(); }
```

---

### Q430. What is Content negotiation?

**Answer:** Return different response formats based on Accept header.

```typescript
@Get(':id')
findOne(@Param('id') id: string, @Headers('accept') accept: string) {
  const data = this.service.findOne(id);
  if (accept?.includes('application/xml')) return this.toXml(data);
  return data;
}
```

---

## Part 6: Testing & DevOps

### Q431. How do you unit test a NestJS service?

**Answer:** Use `@nestjs/testing` to create a testing module with mocked dependencies.

```typescript
describe('UsersService', () => {
  let service: UsersService;
  let repo: Repository<User>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UsersService,
        { provide: getRepositoryToken(User), useValue: { find: jest.fn(), save: jest.fn() } },
      ],
    }).compile();
    service = module.get(UsersService);
    repo = module.get(getRepositoryToken(User));
  });

  it('should find all users', async () => {
    jest.spyOn(repo, 'find').mockResolvedValue([{ id: 1, name: 'John' }]);
    expect(await service.findAll()).toHaveLength(1);
  });
});
```

---

### Q432. How do you unit test a NestJS controller?

**Answer:** Mock the service layer and test controller methods.

```typescript
describe('UsersController', () => {
  let controller: UsersController;
  const mockService = { findAll: jest.fn(), findOne: jest.fn() };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [{ provide: UsersService, useValue: mockService }],
    }).compile();
    controller = module.get(UsersController);
  });

  it('should return users', async () => {
    mockService.findAll.mockResolvedValue([{ id: 1 }]);
    expect(await controller.findAll()).toEqual([{ id: 1 }]);
  });
});
```

---

### Q433. How do you test Guards?

**Answer:** Test guard logic with mock ExecutionContext.

```typescript
describe('RolesGuard', () => {
  it('should allow admin role', () => {
    jest.spyOn(reflector, 'getAllAndOverride').mockReturnValue(['admin']);
    const context = createMockExecutionContext({ user: { roles: ['admin'] } });
    expect(guard.canActivate(context)).toBe(true);
  });
});
```

---

### Q434. How do you test Pipes?

**Answer:** Test pipe transform logic directly.

```typescript
describe('ParseIntPipe', () => {
  it('should parse valid integer', () => {
    expect(pipe.transform('42', { type: 'param', metatype: Number, data: 'id' })).toBe(42);
  });
  it('should throw on invalid input', () => {
    expect(() => pipe.transform('abc', { type: 'param', metatype: Number, data: 'id' }))
      .toThrow(BadRequestException);
  });
});
```

---

### Q435. How do you test Interceptors?

**Answer:** Test interceptor with mock CallHandler.

```typescript
it('should wrap response', (done) => {
  const interceptor = new TransformInterceptor();
  interceptor.intercept({} as ExecutionContext, { handle: () => of({ id: 1 }) })
    .subscribe(result => { expect(result.success).toBe(true); done(); });
});
```

---

### Q436. How do you E2E test NestJS apps?

**Answer:** Use Supertest with a full application instance.

```typescript
describe('UsersController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const module = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = module.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    await app.init();
  });

  it('/users (GET)', () => request(app.getHttpServer()).get('/users').expect(200));
  afterAll(async () => { await app.close(); });
});
```

---

### Q437. How do you mock ConfigService in tests?

**Answer:** Provide a mock ConfigService with predefined values.

```typescript
const mockConfigService = {
  get: jest.fn((key: string) => ({ JWT_SECRET: 'test-secret', DATABASE_URL: 'postgres://test' }[key])),
};
{ provide: ConfigService, useValue: mockConfigService }
```

---

### Q438. How do you test with a test database?

**Answer:** Use a separate test database with setup/teardown.

```typescript
afterEach(async () => { await dataSource.query('TRUNCATE users CASCADE'); });
```

---

### Q439. How do you test WebSocket gateways?

**Answer:** Use socket.io-client to connect to test gateway.

```typescript
const client = io('http://localhost:3000');
client.emit('message', 'hello');
client.on('message', (data) => { expect(data.data).toBe('hello'); client.disconnect(); done(); });
```

---

### Q440. How do you test GraphQL resolvers?

**Answer:** Send GraphQL queries via supertest.

```typescript
return request(app.getHttpServer())
  .post('/graphql')
  .send({ query: '{ users { id email } }' })
  .expect(200);
```

---

### Q441. How do you test Exception Filters?

**Answer:** Test filter catch method with mock ArgumentsHost.

```typescript
it('should format error response', () => {
  const filter = new HttpExceptionFilter();
  const host = createMockArgumentsHost();
  filter.catch(new NotFoundException('Not found'), host);
  expect(mockResponse.status).toHaveBeenCalledWith(404);
});
```

---

### Q442. How do you test Middleware?

**Answer:** Test middleware function with mock req, res, next.

```typescript
it('should call next', () => {
  const next = jest.fn();
  loggerMiddleware(mockReq, mockRes, next);
  expect(next).toHaveBeenCalled();
});
```

---

### Q443. How do you test Custom Decorators?

**Answer:** Test decorator factory output and param extraction.

```typescript
it('should extract user from request', () => {
  const decorator = CurrentUser(undefined, createMockExecutionContext({ user: { id: 1 } }));
  expect(decorator).toEqual({ id: 1 });
});
```

---

### Q444. How do you test Microservices?

**Answer:** Create microservice testing module and send messages.

```typescript
const app = await Test.createTestingModule({ controllers: [MathController] }).compile();
const microservice = app.createNestMicroservice({ transport: Transport.TCP });
await microservice.listen();
const client = ClientProxyFactory.create({ transport: Transport.TCP, options: { port: 3001 } });
const result = await client.send({ cmd: 'sum' }, [1, 2, 3]).toPromise();
expect(result).toBe(6);
```

---

### Q445. How do you test Bull queue processors?

**Answer:** Mock Queue and test processor methods directly.

```typescript
it('should process email job', async () => {
  const job = { data: { email: 'test@test.com' } } as Job;
  await processor.handleWelcome(job);
  expect(emailService.send).toHaveBeenCalledWith('test@test.com', 'Welcome!');
});
```

---

### Q446. How do you achieve test coverage?

**Answer:** Configure Jest coverage thresholds in package.json.

```json
"jest": {
  "coverageThreshold": { "global": { "branches": 80, "functions": 80, "lines": 80 } }
}
```

---

### Q447. How do you use `@nestjs/testing` overrideProvider?

**Answer:** Override providers in testing module.

```typescript
const module = await Test.createTestingModule({ imports: [AppModule] })
  .overrideProvider(EmailService)
  .useValue({ send: jest.fn() })
  .compile();
```

---

### Q448. How do you test Authentication flows?

**Answer:** E2E test login and protected routes.

```typescript
it('should login and access protected route', async () => {
  const { body } = await request(app.getHttpServer())
    .post('/auth/login').send({ email: 'test@test.com', password: 'password' });
  return request(app.getHttpServer())
    .get('/profile').set('Authorization', `Bearer ${body.access_token}`).expect(200);
});
```

---

### Q449. How do you use Jest mocks with NestJS?

**Answer:** Use jest.fn() and jest.spyOn for mocking.

```typescript
const mockRepo = { find: jest.fn(), save: jest.fn(), delete: jest.fn() };
jest.spyOn(service, 'findAll').mockResolvedValue([]);
```

---

### Q450. How do you test ValidationPipe behavior?

**Answer:** E2E test with invalid payloads.

```typescript
it('should reject invalid email', () => {
  return request(app.getHttpServer())
    .post('/users').send({ email: 'invalid', name: 'John' })
    .expect(400);
});
```

---

### Q451. How do you run tests in watch mode?

**Answer:** Use Jest watch mode via npm script.

```bash
npm run test:watch
npm run test:cov
npm run test:e2e
```

---

### Q452. How do you test Scheduled tasks?

**Answer:** Mock SchedulerRegistry and test cron handler directly.

```typescript
it('should run cron handler', () => {
  service.handleCron();
  expect(logger.log).toHaveBeenCalledWith('Running cron job');
});
```

---

### Q453. How do you test Event Emitters?

**Answer:** Spy on eventEmitter.emit and verify event handlers.

```typescript
it('should emit order.created event', async () => {
  const spy = jest.spyOn(eventEmitter, 'emit');
  await service.createOrder(dto);
  expect(spy).toHaveBeenCalledWith('order.created', expect.any(Object));
});
```

---

### Q454. How do you integration test with TypeORM?

**Answer:** Use real database with Testcontainers or Docker.

```typescript
beforeAll(async () => {
  const container = await new PostgreSqlContainer().start();
  module = await Test.createTestingModule({
    imports: [TypeOrmModule.forRoot({ type: 'postgres', host: container.getHost(), ... })],
  }).compile();
});
```

---

### Q455. How do you snapshot test API responses?

**Answer:** Use Jest snapshot testing for response structure.

```typescript
it('should match user response snapshot', async () => {
  const result = await controller.findOne('1');
  expect(result).toMatchSnapshot();
});
```

---

### Q456. How do you test file upload endpoints?

**Answer:** Use supertest attach for multipart uploads.

```typescript
return request(app.getHttpServer())
  .post('/upload')
  .attach('file', 'test/fixtures/test.jpg')
  .expect(201);
```

---

### Q457. How do you mock HTTP requests with `@nestjs/axios`?

**Answer:** Mock HttpService in testing module.

```typescript
{ provide: HttpService, useValue: { get: jest.fn().mockReturnValue(of({ data: { id: 1 } })) } }
```

---

### Q458. How do you test Rate Limiting?

**Answer:** Send multiple requests and verify 429 response.

```typescript
for (let i = 0; i < 11; i++) await request(app.getHttpServer()).get('/api/data');
const res = await request(app.getHttpServer()).get('/api/data');
expect(res.status).toBe(429);
```

---

### Q459. How do you test Health Check endpoints?

**Answer:** Verify health endpoint returns expected status.

```typescript
it('/health (GET)', () => {
  return request(app.getHttpServer())
    .get('/health')
    .expect(200)
    .expect(res => expect(res.body.status).toBe('ok'));
});
```

---

### Q460. How do you parallelize E2E tests?

**Answer:** Use Jest `--maxWorkers` and isolated test databases per worker.

```bash
npm run test:e2e -- --maxWorkers=4
```

---

### Q461. How do you test Swagger documentation?

**Answer:** Verify OpenAPI spec is generated correctly.

```typescript
it('should serve swagger docs', () => {
  return request(app.getHttpServer()).get('/api/docs-json').expect(200)
    .expect(res => expect(res.body.openapi).toBeDefined());
});
```

---

### Q462. How do you test Custom Providers?

**Answer:** Verify factory providers return correct instances.

```typescript
it('should inject config value', () => {
  const config = module.get('CONFIG');
  expect(config.apiKey).toBe('test-key');
});
```

---

### Q463. How do you test Request-scoped providers?

**Answer:** Use REQUEST provider mock in testing module.

```typescript
{ provide: REQUEST, useValue: { headers: { 'x-tenant-id': 'tenant-1' } } }
```

---

### Q464. How do you test Dynamic Modules?

**Answer:** Import dynamic module with test configuration.

```typescript
const module = await Test.createTestingModule({
  imports: [DatabaseModule.forRoot({ host: 'localhost', database: 'test' })],
}).compile();
```

---

### Q465. How do you use Faker for test data?

**Answer:** Generate realistic test data with @faker-js/faker.

```typescript
import { faker } from '@faker-js/faker';

const user = { name: faker.person.fullName(), email: faker.internet.email() };
await repo.save(user);
```

---

### Q466. How do you test Cache behavior?

**Answer:** Verify cache hit/miss in service tests.

```typescript
it('should return cached value on second call', async () => {
  await service.findOne(1);
  await service.findOne(1);
  expect(repo.findOne).toHaveBeenCalledTimes(1);
});
```

---

### Q467. How do you test Global pipes and filters?

**Answer:** Apply same global config in E2E test setup.

```typescript
app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
app.useGlobalFilters(new AllExceptionsFilter());
```

---

### Q468. How do you test API versioning?

**Answer:** Test different version endpoints return correct responses.

```typescript
await request(app.getHttpServer()).get('/users').set('X-API-Version', '1').expect(200);
await request(app.getHttpServer()).get('/users').set('X-API-Version', '2').expect(200);
```

---

### Q469. How do you test Lazy-loaded modules?

**Answer:** Mock LazyModuleLoader and verify module loading.

```typescript
jest.spyOn(lazyLoader, 'load').mockResolvedValue(mockModuleRef);
await service.loadFeature();
expect(lazyLoader.load).toHaveBeenCalled();
```

---

### Q470. How do you set up test fixtures?

**Answer:** Create reusable test data factories.

```typescript
export const createTestUser = (overrides = {}) => ({
  name: 'Test User', email: 'test@test.com', password: 'hashed', ...overrides,
});
```

---

## Part 7: Architecture & Best Practices

### Q471. What is Clean Architecture in NestJS?

**Answer:** Separate concerns into layers: domain, application, infrastructure, presentation.

```
src/
  domain/         # Entities, value objects, domain services
  application/    # Use cases, DTOs, interfaces
  infrastructure/ # Database, external APIs, repositories
  presentation/   # Controllers, gateways, resolvers
```

---

### Q472. What is Hexagonal Architecture (Ports & Adapters)?

**Answer:** Core business logic isolated from external dependencies via interfaces.

```typescript
// Port (interface)
export interface IUserRepository {
  findById(id: string): Promise<User>;
}

// Adapter (implementation)
@Injectable()
export class TypeOrmUserRepository implements IUserRepository {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}
  findById(id: string) { return this.repo.findOne({ where: { id } }); }
}
```

---

### Q473. What is Domain-Driven Design (DDD) in NestJS?

**Answer:** Organize code around business domains with bounded contexts.

```typescript
// Bounded contexts as separate modules
@Module({ imports: [OrdersModule, PaymentsModule, InventoryModule] })
export class AppModule {}
```

---

### Q474. What is SOLID principles in NestJS?

**Answer:** Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion — naturally supported by NestJS DI.

```typescript
// Single Responsibility - each service has one job
@Injectable() export class EmailService { send() {} }
@Injectable() export class UserService { create() {} }

// Dependency Inversion - depend on abstractions
constructor(private readonly repo: IUserRepository) {}
```

---

### Q475. What is Repository pattern best practices?

**Answer:** Keep repositories focused on data access; business logic belongs in services.

```typescript
@Injectable()
export class UserRepository {
  findByEmail(email: string) { return this.repo.findOne({ where: { email } }); }
  save(user: User) { return this.repo.save(user); }
}

@Injectable()
export class UserService {
  async register(dto: RegisterDto) {
    const existing = await this.repo.findByEmail(dto.email);
    if (existing) throw new ConflictException();
    return this.repo.save({ ...dto, password: await bcrypt.hash(dto.password, 12) });
  }
}
```

---

### Q476. What is Error handling best practices?

**Answer:** Use built-in exceptions, global filters, and consistent error format.

```typescript
// Service layer - throw domain exceptions
if (!user) throw new NotFoundException(`User #${id} not found`);

// Global filter - consistent format
{ statusCode: 404, message: 'Not found', error: 'Not Found', timestamp: '...' }
```

---

### Q477. What is Logging best practices?

**Answer:** Use structured logging with correlation IDs and appropriate log levels.

```typescript
this.logger.log(`Creating user: ${dto.email}`);
this.logger.warn(`Rate limit approaching for IP: ${ip}`);
this.logger.error(`Payment failed for order ${orderId}`, error.stack);
```

---

### Q478. What is API design best practices?

**Answer:** RESTful conventions, consistent naming, proper HTTP methods and status codes.

```typescript
GET    /users          // List
GET    /users/:id      // Get one
POST   /users          // Create (201)
PATCH  /users/:id      // Partial update
PUT    /users/:id      // Full replace
DELETE /users/:id      // Delete (204)
```

---

### Q479. What is Module organization best practices?

**Answer:** One module per feature; shared module for common utilities; avoid circular deps.

```typescript
src/
  users/
    users.module.ts
    users.controller.ts
    users.service.ts
    dto/
    entities/
  auth/
  shared/
    shared.module.ts
  app.module.ts
```

---

### Q480. What is Performance optimization tips?

**Answer:** Caching, compression, connection pooling, query optimization, clustering.

```typescript
// 1. Cache frequent queries
// 2. Use select specific columns
// 3. Pagination always
// 4. Index frequently queried columns
// 5. Use Fastify in production
// 6. PM2 cluster mode
```

---

### Q481. What is NestJS anti-patterns to avoid?

**Answer:** Common mistakes that lead to poor NestJS applications.

```typescript
// ❌ Business logic in controllers
// ❌ God services with too many responsibilities
// ❌ Not using DTOs for validation
// ❌ Using @Res() unnecessarily
// ❌ synchronize: true in production
// ❌ Not using dependency injection
// ❌ Circular dependencies without forwardRef
```

---

### Q482. What is Scalability patterns for NestJS?

**Answer:** Horizontal scaling, stateless design, message queues, caching, read replicas.

```typescript
// Stateless - store session in Redis, not memory
// Queue heavy tasks to Bull
// Cache with Redis
// Multiple instances behind load balancer
```

---

### Q483. What is Microservices vs Monolith decision?

**Answer:** Start monolith; split into microservices when team scale or domain complexity demands it.

```
Monolith: simpler deployment, easier debugging, lower overhead
Microservices: independent scaling, team autonomy, technology diversity
NestJS supports both with hybrid applications
```

---

### Q484. What is Event-Driven Architecture?

**Answer:** Services communicate via events for loose coupling.

```typescript
// Order service publishes event
this.eventEmitter.emit('order.placed', { orderId, userId, total });

// Payment service listens
@OnEvent('order.placed')
async processPayment(event: OrderPlacedEvent) {
  await this.paymentService.charge(event.userId, event.total);
}
```

---

### Q485. What is API Gateway pattern?

**Answer:** Single entry point routing to multiple NestJS microservices.

```typescript
@Controller('api')
export class ApiGatewayController {
  @All('users/*')
  proxyUsers(@Req() req) { return this.client.send({ cmd: 'users' }, req.body); }

  @All('orders/*')
  proxyOrders(@Req() req) { return this.client.send({ cmd: 'orders' }, req.body); }
}
```

---

### Q486. What is Database per Service pattern?

**Answer:** Each microservice owns its database for true independence.

```typescript
// User Service → PostgreSQL (users DB)
// Order Service → MongoDB (orders DB)
// Analytics Service → ClickHouse (analytics DB)
```

---

### Q487. What is Configuration management best practices?

**Answer:** Environment variables, validation, secrets management, no hardcoded values.

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  validationSchema: Joi.object({ DATABASE_URL: Joi.string().required() }),
});
// Never commit .env files; use vault in production
```

---

### Q488. What is Dependency Injection best practices?

**Answer:** Constructor injection, interface-based dependencies, avoid service locator pattern.

```typescript
// ✅ Constructor injection
constructor(private readonly usersService: UsersService) {}

// ❌ Avoid ModuleRef.get() unless dynamic loading needed
```

---

### Q489. What is Code splitting for large NestJS apps?

**Answer:** Feature modules, lazy loading, monorepo with shared libraries.

```typescript
// Lazy load heavy modules
const moduleRef = await this.lazyModuleLoader.load(() => ReportsModule);

// Shared library for common code
import { PaginationDto } from '@app/common';
```

---

### Q490. What is Observability (Logs, Metrics, Traces)?

**Answer:** Three pillars of production monitoring for NestJS apps.

```typescript
// Logs: Pino/Winston structured logging
// Metrics: Prometheus counters/histograms
// Traces: OpenTelemetry distributed tracing
// Health: @nestjs/terminus health checks
```

---

### Q491. What is Zero-downtime deployment?

**Answer:** Deploy new versions without service interruption.

```typescript
// Kubernetes rolling updates
// PM2 reload
// Blue-green deployment
// Health check before routing traffic
app.enableShutdownHooks(); // graceful connection draining
```

---

### Q492. What is NestJS project structure for enterprise?

**Answer:** Scalable folder structure for large applications.

```
src/
  modules/
    users/
      controllers/
      services/
      dto/
      entities/
      interfaces/
      users.module.ts
  common/
    decorators/
    filters/
    guards/
    interceptors/
    pipes/
  config/
  main.ts
```

---

### Q493. What is Documentation best practices?

**Answer:** Swagger for API docs, JSDoc for complex logic, README for setup.

```typescript
@ApiTags('users')
@ApiOperation({ summary: 'Create a new user' })
@ApiResponse({ status: 201, type: User })
@Post()
create(@Body() dto: CreateUserDto) {}
```

---

### Q494. What is Migration strategy from Express to NestJS?

**Answer:** Incremental migration using Strangler Fig pattern.

```typescript
// Step 1: Set up NestJS alongside Express
// Step 2: Migrate one route group at a time
// Step 3: Share database/models initially
// Step 4: Decommission Express routes gradually
```

---

### Q495. What is Multi-tenancy architecture?

**Answer:** Support multiple tenants in a single application instance.

```typescript
// Strategy 1: Shared DB, tenant column
@Column() tenantId: string;

// Strategy 2: Schema per tenant
await queryRunner.createSchema(`tenant_${tenantId}`);

// Strategy 3: Database per tenant
const connection = await createConnection({ database: `tenant_${tenantId}` });
```

---

### Q496. What is NestJS vs other Node.js frameworks?

**Answer:** Comparison with Express, Fastify, Hapi, AdonisJS.

```
NestJS:  Opinionated, TypeScript-first, DI, modular, enterprise-ready
Express: Minimal, flexible, large ecosystem, no structure enforced
Fastify: Performance-focused, schema validation, plugin architecture
AdonisJS: Full-stack, MVC, ORM included, Laravel-like
```

---

### Q497. What is Serverless NestJS with AWS Lambda?

**Answer:** Deploy NestJS as serverless functions.

```typescript
import { NestFactory } from '@nestjs/core';
import { ExpressAdapter } from '@nestjs/platform-express';
import { configure as serverlessExpress } from '@vendia/serverless-express';
import express from 'express';

let cachedServer;
async function bootstrap() {
  const expressApp = express();
  const app = await NestFactory.create(AppModule, new ExpressAdapter(expressApp));
  await app.init();
  return serverlessExpress({ app: expressApp });
}

export const handler = async (event, context) => {
  cachedServer = cachedServer ?? await bootstrap();
  return cachedServer(event, context);
};
```

---

### Q498. What is GraphQL vs REST decision in NestJS?

**Answer:** Choose based on client needs and data fetching patterns.

```
REST: Simple CRUD, caching, well-understood, file uploads
GraphQL: Complex data requirements, mobile apps, multiple clients, real-time subscriptions
NestJS supports both equally well
```

---

### Q499. What is NestJS future and ecosystem?

**Answer:** Active development with growing ecosystem of official and community packages.

```
Official: @nestjs/typeorm, @nestjs/graphql, @nestjs/microservices, @nestjs/swagger
Community: @nestjs/passport, nestjs-prisma, @nestjs/bull, @willsoto/nestjs-prometheus
Trends: Microservices, GraphQL Federation, Serverless, Monorepos
```

---

### Q500. What are top NestJS interview tips?

**Answer:** Key areas to focus on for NestJS interviews.

```
1. Core concepts: Modules, Controllers, Providers, DI
2. Request lifecycle: Middleware → Guards → Interceptors → Pipes → Handler
3. Authentication: JWT, Passport strategies, Guards
4. Database: TypeORM/Mongoose integration, relations, migrations
5. Testing: Unit tests with @nestjs/testing, E2E with Supertest
6. Advanced: Microservices, GraphQL, WebSockets, CQRS
7. Best practices: SOLID, Clean Architecture, error handling
8. Be ready to write code snippets live!
```

---

## Quick Reference Cheat Sheet

| Concept | Decorator/Tool | Purpose |
|---------|---------------|---------|
| Module | `@Module()` | Organize code |
| Controller | `@Controller()` | Handle HTTP routes |
| Service | `@Injectable()` | Business logic |
| Pipe | `@UsePipes()` | Transform/validate input |
| Guard | `@UseGuards()` | Authorization |
| Interceptor | `@UseInterceptors()` | Cross-cutting concerns |
| Filter | `@UseFilters()` | Exception handling |
| Middleware | `MiddlewareConsumer` | Pre-handler processing |
| DTO | `class-validator` | Input validation |
| Config | `ConfigModule` | Environment variables |
| Auth | `@nestjs/passport` | Authentication |
| DB | `@nestjs/typeorm` | Database ORM |
| Cache | `@nestjs/cache-manager` | Caching |
| Queue | `@nestjs/bull` | Background jobs |
| WS | `@WebSocketGateway()` | WebSockets |
| GQL | `@Resolver()` | GraphQL |
| MS | `@MessagePattern()` | Microservices |
| Test | `@nestjs/testing` | Unit/E2E testing |
| Docs | `@nestjs/swagger` | API documentation |
| Health | `@nestjs/terminus` | Health checks |

---

**Happy Learning & Good Luck with your NestJS Interview! 🚀**

> **Tip:** Practice writing code snippets from memory. Understanding the *why* behind each concept matters more than memorizing answers.

