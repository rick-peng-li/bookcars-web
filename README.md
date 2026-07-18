# BookCars - 汽车租赁平台

BookCars 是一个功能完整的汽车租赁平台，包含管理后台、前端网站和移动应用，支持 Stripe 和 PayPal 支付网关。

![Build](https://github.com/aelassas/bookcars/actions/workflows/build.yml/badge.svg)
![Test](https://github.com/aelassas/bookcars/actions/workflows/test.yml/badge.svg)
![Coverage](https://img.shields.io/codecov/c/github/aelassas/bookcars?label=coverage)

## 项目概述

BookCars 提供完整的汽车租赁解决方案，支持单供应商和多供应商模式。供应商可以通过管理后台管理车辆和预订，客户可以通过 Web 前端或移动应用搜索、预订车辆。

## 架构技术

### 技术栈

| 模块 | 技术 |
|------|------|
| 后端 | Node.js + Express + TypeScript |
| 数据库 | MongoDB (Mongoose) |
| 前端 | React + TypeScript + Vite |
| 管理后台 | React + Material UI + TypeScript |
| 移动端 | React Native + Expo |
| 支付 | Stripe, PayPal |
| 安全 | JWT, Helmet, bcrypt |
| 测试 | Jest + Supertest |

### 项目结构

```
bookcars-web/
├── admin/              # 管理后台 (React + Material UI)
├── backend/            # 后端服务 (Node.js + Express)
├── frontend/           # 前端网站 (React)
├── mobile/             # 移动端应用 (React Native)
├── packages/           # 共享包
│   ├── bookcars-helper    # 工具函数
│   ├── bookcars-types     # TypeScript 类型定义
│   ├── currency-converter # 货币转换
│   ├── disable-react-devtools # React DevTools 禁用
│   └── reactjs-social-login # 社交登录组件
├── __config/           # 配置文件
├── __scripts/          # 部署脚本
└── __services/         # 系统服务配置
```

## 模块功能

### 后端模块 (backend)

后端提供 RESTful API，处理所有业务逻辑：

**路由模块:**
- `userRoutes` - 用户认证、注册、资料管理
- `carRoutes` - 车辆管理、搜索、筛选
- `bookingRoutes` - 预订管理、创建、取消
- `locationRoutes` - 取还车地点管理
- `supplierRoutes` - 供应商管理
- `paymentRoutes` - 支付处理 (Stripe, PayPal)
- `countryRoutes` - 国家管理
- `notificationRoutes` - 通知管理
- `settingRoutes` - 系统设置

**核心控制器:**
- `userController` - 用户注册、登录、资料更新、头像/驾照管理
- `carController` - 车辆 CRUD、多媒体管理、定价
- `bookingController` - 预订创建、取消、状态管理
- `supplierController` - 供应商管理、合同管理
- `paymentController` - 支付处理、退款

### 前端模块 (frontend)

面向客户的 Web 网站，包含以下功能：

**页面:**
- `Home` - 首页，展示车辆和促销
- `Search` - 车辆搜索，按地点、时间筛选
- `Checkout` - 结账流程，支持多种支付方式
- `Bookings` - 我的预订列表
- `Booking` - 预订详情
- `SignIn/SignUp` - 用户登录/注册
- `Settings` - 用户设置
- `Locations` - 取还车地点列表
- `Suppliers` - 供应商列表
- `About/Faq/Contact` - 关于、常见问题、联系方式

**服务层:**
- `UserService` - 用户认证、资料管理
- `CarService` - 车辆搜索、详情
- `BookingService` - 预订管理
- `SupplierService` - 供应商信息
- `LocationService` - 地点管理
- `PaymentService` - 支付处理

### 管理后台模块 (admin)

面向管理员和供应商的管理后台：

**管理功能:**
- 用户管理 - 查看、编辑、禁用用户
- 车辆管理 - 添加、编辑、删除车辆，管理定价和可用性
- 预订管理 - 查看所有预订，更新状态
- 供应商管理 - 创建、审核供应商账户
- 地点管理 - 添加取还车地点
- 国家管理 - 支持多国家和货币
- 通知管理 - 系统通知配置
- 支付管理 - 查看交易记录

**核心组件:**
- `VehicleScheduler` - 车辆日程调度器
- `BookingList` - 预订列表
- `CarList` - 车辆列表
- `UserList` - 用户列表
- `SupplierList` - 供应商列表

### 移动端模块 (mobile)

基于 React Native + Expo 的跨平台移动应用：

**功能:**
- 用户登录/注册
- 车辆搜索和预订
- 预订管理
- 支付处理
- 通知推送
- 设置管理

## API 接口

### 用户认证接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/sign-up` | POST | 用户注册 |
| `/api/sign-in/frontend` | POST | 用户登录 |
| `/api/social-sign-in` | POST | 社交登录 |
| `/api/sign-out` | POST | 退出登录 |
| `/api/activate` | POST | 激活账户 |
| `/api/change-password` | POST | 修改密码 |
| `/api/update-user` | POST | 更新用户资料 |
| `/api/update-avatar` | POST | 更新头像 |
| `/api/update-license` | POST | 更新驾照 |

### 车辆接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/frontend-cars/:page/:size` | POST | 前端车辆列表 |
| `/api/car/:id/:language` | GET | 车辆详情 |
| `/api/booking-cars/:page/:size` | POST | 可预订车辆列表 |

### 预订接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/checkout` | POST | 创建预订并结账 |
| `/api/bookings/:page/:size/:language` | POST | 用户预订列表 |
| `/api/booking/:id/:language` | GET | 预订详情 |
| `/api/update-booking` | PUT | 更新预订 |
| `/api/cancel-booking/:id` | POST | 取消预订 |

### 供应商接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/all-suppliers` | GET | 所有供应商 |
| `/api/suppliers/:page/:size` | GET | 供应商列表 |
| `/api/frontend-suppliers` | POST | 前端供应商列表 |

### 地点接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/locations/:page/:size/:language` | GET | 地点列表 |
| `/api/location/:id/:language` | GET | 地点详情 |
| `/api/locations-with-position/:language` | GET | 带位置信息的地点 |

### 支付接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/create-checkout-session` | POST | 创建 Stripe 结账会话 |
| `/api/check-checkout-session/:sessionId` | POST | 检查 Stripe 结账会话 |
| `/api/create-payment-intent` | POST | 创建 Stripe 支付意图 |
| `/api/create-paypal-order` | POST | 创建 PayPal 订单 |
| `/api/check-paypal-order/:bookingId/:orderId` | POST | 检查 PayPal 订单 |

### 设置接口

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/settings` | GET | 获取系统设置 |

## 功能特性

### 供应商与车队管理

- 供应商管理和合同管理
- 支持单供应商和多供应商模式
- 车辆车队管理
- 灵活的车辆可用性时间设置
- 车辆日程调度器
- 自动通知系统

### 定价与支付

- 动态价格计算：小时、日、周、双周、月费率
- 基于日期的价格调整
- 多种支付网关：Stripe、PayPal
- 多种支付方式：信用卡、PayPal、Google Pay、Apple Pay、柜台支付、全额支付、押金支付

### 地点与搜索

- 分层地点结构（国家、地图、停车场）
- 基于位置的搜索，支持嵌套子地点
- 地点和停车场地图显示

### 用户体验

- 用户管理
- 多种登录方式：Google、Facebook、Apple、邮箱
- 多语言支持：英语、法语、西班牙语
- 多货币支持
- 多种分页样式：经典分页、无限滚动
- 推送通知

### 安全与性能

- 防护 XSS、XST、CSRF、MITM、DDoS 攻击
- 响应式管理后台和前端
- Android 和 iOS 原生移动应用（单一代码库）
- Docker 支持，便于部署
- 错误监控和性能追踪

## 启动方式

### 环境要求

- Node.js >= 20
- MongoDB >= 6
- npm >= 10

### 后端启动

```bash
cd backend
npm install
cp .env.example .env
# 编辑 .env 文件配置数据库连接等
npm run dev
```

### 前端启动

```bash
cd frontend
npm install
cp .env.example .env
# 编辑 .env 文件配置后端地址
npm run dev
```

### 管理后台启动

```bash
cd admin
npm install
cp .env.example .env
# 编辑 .env 文件配置后端地址
npm run dev
```

### 移动端启动

```bash
cd mobile
npm install
cp .env.example .env
# 编辑 .env 文件配置后端地址
npx expo start
```

### Docker 部署

```bash
# 后端
cd backend
docker build -t bookcars-backend .
docker run -p 3000:3000 bookcars-backend

# 前端
cd frontend
docker build -t bookcars-frontend .
docker run -p 3002:80 bookcars-frontend

# 管理后台
cd admin
docker build -t bookcars-admin .
docker run -p 3001:80 bookcars-admin
```

## 配置说明

### 环境变量

后端 `.env` 文件关键配置：

```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/bookcars
JWT_SECRET=your-secret-key
COOKIE_SECRET=your-cookie-secret
STRIPE_API_KEY=your-stripe-key
PAYPAL_CLIENT_ID=your-paypal-client-id
PAYPAL_CLIENT_SECRET=your-paypal-secret
```

前端 `.env` 文件关键配置：

```
VITE_API_URL=http://localhost:3000
VITE_APP_TYPE=frontend
```

## 许可证

BookCars 采用 [MIT 许可证](LICENSE)。
