# sgmain 算法&指纹
Android设备指纹研究 设备环境风险检测 sgmainso x-mini-wua x-sign   
模型还挺厉害的，能分析出个大概，有没有技术大佬一起研究呀 t.me/hookstudy  
## 分析对象

这次分析的对象是淘宝客户端里的 mtop.alibaba.cro.umid.reped 接口，也就是 repEd.json 对应的设备指纹上报链路。抓到的同类流量里还混有不少诊断报文，真正属于目标接口的加密请求并不多，所以分析前要先按请求特征筛选样本。

## 分层结构

repEd 的上报内容经过了两层封装。外层是请求体加密，解码后得到 JSON 明文。内层是 et.es 结构，承载探测条目和页面状态，解析后才能看到指纹字段。核心的 securitybody 由 SGCipher 加密生成的主体和分页压缩数据拼接而成，两段按固定格式组合后随请求提交。

## 验证思路

验证时不会只看能否解出明文，而是把每个样本解密、解析，再按原格式重新加密，并与原始报文逐字节比对。外层和内层都要往返一致，同时用脚本跑出逐样本结果，确认目标样本通过、非目标样本按原因跳过。

## repEd.json 报文样本与采集原理

### 两类报文概况

reped.json 里真正通过 mtop.alibaba.cro.umid.reped 上报的加密请求只有两条，路径都是 POST /gw/mtop.alibaba.cro.umid.reped/1.0/。外层请求体形如 {"request":"{\"os\":\"0\",\"pt\":\"1\",\"e\":\"...\",\"pv\":\"...\",\"nv\":\"3.0\",\"body\":\"<密文>\"}"}，body 解密后得到 bi / cs / et，其中 et.es 再解出探测条目。

### 一：网络与传感器摘要

- 0864_9487（net_iface_mac）= (wlan0)3a:7c:91:2e:b4:08(rmnet_data1)9e:14:c6:73:5a:d2(ifb0)42:f8:0d:ab:61:97
- 6980_cecf（sensor_list_digest）= 7c1e9a3f5b2d48c6e9017a4f8d3b62c0e5f19a47
- b616_cecf（net_type）= 1

遍历当前网络接口，按 (接口名)MAC 拼成字符串。传感器字段先枚举设备传感器列表，再做摘要压缩成长度固定的哈希值。

### 二：文件系统元数据

- 284e_7c1c（sysapp_path_inode）= ,,,,7412,7208,
- a506_7c1c（mount_root_meta）= {"/data":"0000007A2C5D1E90001A6B3C8D4E2F51001A6B3C8D4E2F51", "/dev":"001A6B3C8D4E2F51001B7C4D9E5F3A62"}
- bced_7c1c（data_dir_timestamps）= 512384.142999992,512384.142999992,512384.147999998,512384.951999997,1796238402.614327891,...

对系统应用路径、/data、/dev、/storage 等目录调用 stat()，取 inode、设备号、目录大小和时间戳，缺项用空位占位。这类字段随文件系统状态变化，静态分析里也能看到对应的 stat() 调用链。

### 三：系统属性与硬件规格

- aaca_5e07（handset_model）= 23127PN0CC，2b23_5e07（vendor_brand）= Xiaomi，b07c_5e07（platform_board）= kalama
- fd52_5e07（rom_fingerprint）= Xiaomi/houji/23127PN0CC:14/UKQ1.240116.001/OS2.0.5.0.VNCCNXM:user/release-keys
- a5a4_cecf（cpu_peak_khz）= 2419200，c342_cecf（cpu_core_num）= 8，d38e_cecf（ram_total_kb）= 15032320
- a2c2_cecf（display_res）= 1440*3200，aaa0_cecf（display_res_alt）= 1440*3120

读取系统属性（Build 系列）、/proc 与 /sys 硬件节点和显示接口，原样或规整后上报。

### 四：随机标识的持久化复用

- bd30_0cb5（persist_uuid_file）与 45b7_0cb5（persist_uuid_rand）同为 7b2e4c19-3a8d-4f6e-9c21-5d0a8e6f4b33
- 0864_e097（rand_token_hex）= a4:7d:2c:9f:10:6b，85ba_e097（rand_digest_md5）= 9e3b7c1a5d2f8046b6c7e8f9a0d1c2b3
- 023c_e097（install_uuid）= c85a1f3e-62d4-4b79-8e05-9a3f7c2d1b60

首次随机生成后写入设备文件持久化，后续从文件读取恢复。样本里能同时看到 from file 与 from rand 两路值且结果一致，说明实现上做了双路校对，保证多次上报的随机标识保持稳定。
