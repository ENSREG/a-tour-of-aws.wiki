懶人包：
- AWS IAM（Identity and Access Management）可以幫助我們管理使用者的存取權限、設定 AWS 的各種資源可以由誰來存取
- IAM 不用錢
- IAM 應用了 RBAC（Role-Based Access Control）的概念
  - RBAC 並不是 AWS 獨有的概念，Kubernetes 或是其它網路服務都有可能採用 RBAC 實作存取權限的管理，如果對 RBAC 有一定的了解，不妨參考看看 [
PBAC vs RBAC: Why Role Based Access Control is not Enough](https://blog.plainid.com/why-role-based-access-control-is-not-enough) 這篇文章。

## 個人筆記

IAM 的核心可以分成兩大塊：1. IAM 實體 2. IAM Policy。
IAM Policy 是實際描述存取權的物件（舉例來說：誰可以用 S3、誰不能用 S3），這些 Policy 會綁定至 IAM 實體上。當然，每個 IAM 實體通常會有多個 Policy（使用者不太可能只使用到單一個 AWS 資源）。

## IAM 實體

IAM 實體有三大類：

1\. IAM User

一個 IAM User 代表一個能夠與 AWS 服務互動的使用者（可能透過 AWS management web console、aws-cli、AWS APIs）。

2\. IAM Group

IAM Group 讓 AWS 管理者可以一次性的定義多種不同的使用者群組，並且將每個使用者各個分類：
假設 A 公司有 DevOps Team、Accounting Team、RD Team 等部門，管理者希望每個部門只能存取他們需要的資源（避免錯誤操作或是保密），我們可以先在 IAM 中設立三個 IAM Group，並且將他們所需要的資源設定好（使用 Policy 定義並且附加到 Group），再把每個 IAM User 加入到相對應的 Group。

3\. IAM Role

我們可以為 AWS 資源建立 Role（角色），使該 AWS 資源有能力存取其他位於 AWS 的資源，比如說：我將一個後端服務部署至 AWS EC2 上運作，該服務運作時會定期地將日誌資訊備份到 AWS S3 Bucket 中，這時候我們就會需要為 EC2 建立一個有能力存取 S3 資源的角色。
實際上，我們會先在 IAM 中定義好 Policy，接著再將 Policy 套用到 Role 上面：
- 一個 Policy 可以套用在一個以上的 Role
- 一個 Role 可以包含多個 Policy（准許使用 S3 的 Policy、准許使用 SQS 的 Policy）

## IAM Policy

種類如下：
- Identity-based Policies
- Resource-based Policies
- Permissions Boundaries 
- AWS Organizations SCPs
- S3 Access Control Lists (ACLs)
- Session Policies

其中 Identity-based Policies 可以再分成三類：
- AWS-managed Policy：AWS 預設提供的 Policy。
- Customer-managed Policy：使用者定義的 Policy。
- Inline Policy：內嵌策略，我會在 **內嵌政策** 段落補充。

### 範例：建立使用者
當我們從 AWS IAM 建立新使用者，我們需要為它賦予合適的存取權限：

![image](https://user-images.githubusercontent.com/42661015/205442538-6a46fd76-578c-4f7e-8d72-8464150eba44.png)

一般來說，AWS 提供了三種方式：
- 將使用者加入預先建立好的 IAM Group。
- 從其他使用者（IAM User）複製權限。
- 直接綁定現有的 Policy。

### 內嵌政策
![image](https://user-images.githubusercontent.com/42661015/205443104-30ddaba1-098d-4089-9db0-85c77ae14326.png)

當我們在管理 IAM User/Group 時點選許可分頁，可以看到右上角的**新增內嵌政策**，它與一般的策略相比，有幾點不同：
- 當政策依附的 IAM User/Group 被刪除，該政策也會被刪除。
- 只能有一對一的關係，也就是說 Inline Policy 沒辦法附加在多個 IAM 實體上。
  - 如果想要將該策略附加到多個 IAM 實體，可以考慮將該策略[轉換為客戶受管策略](https://docs.aws.amazon.com/zh_tw/IAM/latest/UserGuide/access_policies_managed-vs-inline.html#convert-inline-to-managed-policy)。


## Best Practice

### 給予帳號適當權限

請不要使用 root user 操作 AWS，當你為組織建立 AWS 帳號後，第一件事情就是為自己建立一個 User Account，並且給予該帳號必備的存取權限。
同時請記得：
- 妥善保管 Secret
- 如果可以，請務必開啟 MFA

> 相關文章可以參考 [AWS 服務和資源的帳戶權限掌控者 - Identify Access Management(IAM)](https://ithelp.ithome.com.tw/articles/10192076)

### IAM 與 EC2

- 如果你希望 Amazon EC2 可以執行某些特定動作，盡量使用 [Instance Profile](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html) 傳遞指定的 IAM Role 到該 Amazon EC2 實體上。
- 當 IAM role 被附加在 EC2 實體上，我們可以在 EC2 的 metadata 中觀察到相關資訊：
```
$ curl http://<EC2_IP>/latest/meta-data/iam/info
```

### IAM 與 S3
- 透過設置 Bucket Policy 可以令 IAM user 和其他 AWS account（包含 cross-account 的情況）有訪問特定 S3 Bucket 的權限。

### IAM 與 Database

- 以 AWS DynamoDB 來說，我們可以透過設定 IAM policy 來決定誰有資格操作指定的 table。
  - 這邊的操作可能是 put、update、delete 等行為。
- 對 Amazon RDS 以及 Aurora 來說，管理者可以使用 IAM DB Authentication 來決定誰有權限存取資料庫的資源。