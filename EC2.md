## Amazon EC2 種類

```
[Type][Generation][cpu][storage]-[Size]
e.g. c3-large (Intel), t3a (AMD), m6g (Amazon Graviton2 CPU)
```

### Type
- General Purpose (`Mac`, `T*`, `M*`, `A*`)
  - T 系列為`[爆量效能執行個體](https://docs.aws.amazon.com/zh_tw/AWSEC2/latest/UserGuide/burstable-performance-instances.html)`
- Compute Optimized (`C*`)
- Memory Optimized (`R*`, `X*`, `Z*`, `U*`)
- Storage Optimized (`I*`, `D*`, `H*`)
  針對 I/O 效能最佳化
- Accelerated Computing (`P*`, `Inf*`, `G*`, `F*`)


### Generation

以數字表示，數字越大的越新。

### Storage
- d (NVMe-based SSD)
- n (enhanced networking capabilities)

### Size

- nano
- micro
- small
- medium
- large
- xlarge
- 2xlarge
- ...
- metal


## 計價方式

### 1. 隨需

### 2. Spot 執行個體

四分鐘初步認識 Savings Plans：[AWS 雲端小學堂 - Savings Plan](https://www.youtube.com/watch?v=5qaOLc0x9qw)

### 3. Savings Plans

### 4. 專用主機

## Best Practice
- [AWS 活用術｜善用 EC2 靈活彈性的 3 個實例](https://www.ithome.com.tw/tech/88767)

## 參考
- [Amazon EC2 執行個體類型](https://aws.amazon.com/tw/ec2/instance-types/)