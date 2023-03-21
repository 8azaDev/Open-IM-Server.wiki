Open IM 在使用 minio 的最新版时，前端在发送图片消息等需要上传文件的消息时，如果使用 SDK （使用的是 WASM SDK）上传二进制的方式，一般会遇到【The authorization header is malformed; the region is wrong; expecting 'us-east-1'】这个问题，经过两天的摸查，我们发现，其出现的主要原因是，对于新版的 minio 服务，默认配置有 Server Location 参数，客户端在获取临时凭证时，需要传入 Location 参数，不然客户端在上传文件时就会卡在这个 API 上【/api/third/minio_storage_credential】，所以解决办法有二：

1. 换用低版本的 minio，我们实测可用的是：docker pull minio/minio:RELEASE.2022-02-12T00-51-25Z
2. 修改 Open IM API Server 的源代码，internal/api/third/minio_storage_credential.go 里的 MinioStorageCredential 函数，添加 Location 参数。