懶人包：
- AWS IAM（Identity and Access Management）可以幫助我們管理使用者的存取權限、設定 AWS 的各種資源可以由誰來存取
- IAM 不用錢
- IAM 應用了 RBAC（Role-Based Access Control）的概念
  - RBAC 並不是 AWS 獨有的概念，Kubernetes 或是其它網路服務都有可能採用 RBAC 實作存取權限的管理，如果對 RBAC 有一定的了解，不妨參考看看 [
PBAC vs RBAC: Why Role Based Access Control is not Enough](https://blog.plainid.com/why-role-based-access-control-is-not-enough) 這篇文章。

## 個人筆記

IAM 的核心可以分成兩大塊：1. IAM 實體 2. IAM Policy。
IAM Policy 是實際描述存取權的物件（誰可以用 S3、誰不能用 S3），這些 Policy 會綁定至 IAM 實體上。當然，每個 IAM 實體通常會有多個 Policy（使用者不太可能只使用到單一個 AWS 資源）。

### IAM 實體

IAM 實體有三大類：
1. IAM USER
2. IAM Group
3. IAM Role

### IAM Policy

IAM Policy 也有三大類：
- AWS-managed Policy
- Customer-managed Policy
- Inline Policy

### Best Practice

請不要使用 root user 操作 AWS，當你為組織建立 AWS 帳號後，第一件事情就是為自己建立一個 User Account，並且給予該帳號必備的存取權限。
同時請記得：
- 妥善保管 Secret
- 如果可以，請開啟 MFA

> 相關文章可以參考 [AWS 服務和資源的帳戶權限掌控者 - Identify Access Management(IAM)](https://ithelp.ithome.com.tw/articles/10192076)