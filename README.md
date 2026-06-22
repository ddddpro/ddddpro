# dddd-pro

`dddd-pro` 是一款面向合法授权安全测试、资产识别与漏洞联动验证的自动化工具。  
项目支持 IP / 网段 / IP:Port / 域名 / URL / 历史结果导入，集成主机发现、端口扫描、协议识别、Web 探测、主动/被动指纹识别、POC 映射、漏洞验证以及文本 / JSON / HTML 结果输出。

## 使用说明

## 一、基础使用

### 1. 查看帮助

```bash
dddd.exe -h
```

### 2. 扫描文件中的多个目标

支持 `url / ip / ip:port / domain` 混合输入：

```bash
dddd.exe -t targets.txt
```

---

## 二、常见扫描方式

### 1. 扫描单个 URL

```bash
dddd.exe -t http://test.com
```

### 2. 扫描单个 IP

```bash
dddd.exe -t 192.168.0.1
```

### 3. 扫描网段

```bash
dddd.exe -t 192.168.0.0/24
```

### 4. 扫描 IP 范围

```bash
dddd.exe -t 192.168.0.1-192.168.0.20
```

### 5. 只做信息收集，不跑漏洞

```bash
dddd.exe -t http://test.com -npoc
```

### 6. 低噪音信息收集

```bash
dddd.exe -t target.txt -npoc -dgp -nd -nhb -ni
```

### 7. 扫描网段但关闭主机发现

```bash
dddd.exe -t 192.168.0.0/24 -Pn
```

### 8. 使用 SYN 扫描

```bash
dddd.exe -t target.txt -st syn -mp masscan.exe
```

---

## 三、漏洞与结果输出

### 1. 只允许指定严重程度模板运行

```bash
dddd.exe -t http://test.com -s critical,high
```

### 2. 排除指定 tags

```bash
dddd.exe -t http://test.com -et xss,redirect,default-login
```

### 3. 指定输出文件

```bash
dddd.exe -t target.txt -o my_result.txt
```

### 4. 指定 JSON 输出

```bash
dddd.exe -t target.txt -ot json -o result.json
```

### 5. 生成 HTML 报告

```bash
dddd.exe -t target.txt -ho report.html
```

---

## 四、网络空间搜索引擎

### 1. Hunter 查询资产

```bash
dddd.exe -hunter -t 'domain.suffix="example.com"'
```

### 2. Fofa 查询资产

```bash
dddd.exe -fofa -t 'app="Nacos"'
```

### 3. Quake 查询资产

```bash
dddd.exe -quake -t 'service:http'
```

---

## 五、反馈与更新建议

若使用工具时遇到指纹误报、漏报问题，或是有优质指纹、POC 补充素材、功能优化思路，均可留言，我会持续迭代更新工具。

---

## 六、免责声明

本项目仅用于合法授权的安全测试、企业安全建设和研究场景。  
使用者必须确保对目标拥有明确授权，并遵守所在地法律法规。  
任何未授权的扫描、探测、利用行为均与本项目无关，风险与责任由使用者自行承担。
