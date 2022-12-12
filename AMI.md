AWS Machine Image（AMI）提供了一個方式，讓使用者可以快速的啟動設定好的 EC2 主機（pre-configured Amazon EC2 instance）。

在部分情況下，啟動多個基於同份 AMI 的主機可以幫助更方便的做到 auto-scaling 或是 backup。

引用官方文件中對於 AMI 的描述：
> AMI 包括下列項目：
> 1. 一或多個 Amazon Elastic Block Store (Amazon EBS) 快照，或若為執行個體後端 AMI，則是執行個體之根磁碟區的範本 (例如作業系統、應用程式伺服器和應用程式)。
> 2. 控制哪些 AWS 帳戶可使用 AMI 啟動執行個體的啟動許可。
> 3. 區塊型設備映射，指定啟動執行個體時連接至該執行個體的磁碟區。

此外，AMI 還有一些特性需要注意：
- AMI 有區域性的限制
- 假設位於 `us-east-1` 的 EC2 想要使用位於 `ap-northeast-1` 的 AMI，我們需要在 AWS console 複製一份 AMI 副本到目標區域中。