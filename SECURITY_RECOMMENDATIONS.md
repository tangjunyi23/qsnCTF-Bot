# 安全加固建议 (Security Hardening Recommendations)

## 1. API 密钥管理

### 当前问题
```python
# ai_speak.py - 第 24-30 行
client = OpenAI(api_key="xxxxxxxx", base_url="https://api.deepseek.com")
vision_client = OpenAI(
    api_key="xxxxxxxxx",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)
```

### 建议修复
```python
import os
from dotenv import load_dotenv

load_dotenv()

client = OpenAI(
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    base_url="https://api.deepseek.com"
)
vision_client = OpenAI(
    api_key=os.getenv("ALIYUN_VISION_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)
```

### 需要创建的文件

**`.env.example`**
```bash
# DeepSeek API Configuration
DEEPSEEK_API_KEY=your_deepseek_api_key_here

# Aliyun Vision API Configuration
ALIYUN_VISION_API_KEY=your_aliyun_api_key_here

# Bot Configuration
AUTHORIZED_GROUPS=934068597,661826320,1018065485,287096053,1021827215
```

**`.gitignore`** (添加)
```
.env
credentials.json
test/
*.log
__pycache__/
*.pyc
```

---

## 2. 凭据文件加密

### 当前问题
```json
// credentials.json - 明文存储
{
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "Cookies": {
        "sl-session": "Tj5QQSkM5mdZNRw77LRC9Q=="
    }
}
```

### 建议修复
```python
import json
import base64
from cryptography.fernet import Fernet
from pathlib import Path

class SecureCredentialsManager:
    """安全的凭据管理器"""
    
    def __init__(self, key_file: Path = Path(".secret_key")):
        self.key_file = key_file
        self.key = self._load_or_create_key()
        self.cipher = Fernet(self.key)
    
    def _load_or_create_key(self) -> bytes:
        """加载或创建加密密钥"""
        if self.key_file.exists():
            with open(self.key_file, "rb") as f:
                return f.read()
        else:
            key = Fernet.generate_key()
            with open(self.key_file, "wb") as f:
                f.write(key)
            # 设置文件权限为只读
            self.key_file.chmod(0o600)
            return key
    
    def save_credentials(self, credentials: dict, file_path: Path):
        """加密保存凭据"""
        json_str = json.dumps(credentials)
        encrypted = self.cipher.encrypt(json_str.encode())
        with open(file_path, "wb") as f:
            f.write(encrypted)
        # 设置文件权限
        file_path.chmod(0o600)
    
    def load_credentials(self, file_path: Path) -> dict:
        """加载并解密凭据"""
        with open(file_path, "rb") as f:
            encrypted = f.read()
        decrypted = self.cipher.decrypt(encrypted)
        return json.loads(decrypted.decode())
```

---

## 3. SSL 验证

### 当前问题
```python
# ai_speak.py - 第 367 行
process = await asyncio.create_subprocess_exec(
    "curl", "-k", "-L", "-o", filename, url,  # -k 禁用 SSL 验证
    ...
)
```

### 建议修复
```python
async def download_image(url: str) -> Optional[str]:
    """使用 httpx 安全下载图片"""
    try:
        filename = f"test/image_{uuid.uuid4().hex}.jpg"
        
        # 使用 httpx，默认启用 SSL 验证
        async with httpx.AsyncClient(timeout=30.0) as client:
            response = await client.get(url, follow_redirects=True)
            response.raise_for_status()
            
            # 保存图片
            with open(filename, "wb") as f:
                f.write(response.content)
            
            logger.info(f"图片已下载到: {filename}")
            return filename
            
    except httpx.HTTPStatusError as e:
        logger.error(f"HTTP错误: {e.response.status_code}")
        return None
    except Exception as e:
        logger.error(f"下载图片异常: {e}")
        return None
```

---

## 4. 配置管理

### 创建配置模块

**`config.py`**
```python
from pydantic import BaseSettings, validator
from typing import Set

class BotSettings(BaseSettings):
    """机器人配置"""
    
    # API Keys
    deepseek_api_key: str
    aliyun_vision_api_key: str
    
    # Bot Info
    bot_name: str = "Saki酱"
    bot_personality: str = "喜欢吐槽，有时候大大咧咧"
    
    # Authorization
    authorized_groups: Set[int]
    
    # Paths
    emoji_folder: str = "./plugins/tupian"
    temp_folder: str = "./test"
    credentials_file: str = "./credentials.json"
    
    # Rate Limiting
    random_reply_cooldown: int = 10
    random_reply_probability: float = 0.1
    
    @validator('authorized_groups', pre=True)
    def parse_groups(cls, v):
        if isinstance(v, str):
            return set(map(int, v.split(',')))
        return v
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

# 全局配置实例
settings = BotSettings()
```

### 使用配置
```python
from config import settings

# 使用配置值
client = OpenAI(
    api_key=settings.deepseek_api_key,
    base_url="https://api.deepseek.com"
)

if group_id in settings.authorized_groups:
    # 处理消息
    pass
```

---

## 5. 输入验证

### 添加输入验证装饰器
```python
import re
from functools import wraps

def validate_command_input(max_length: int = 200):
    """验证命令输入"""
    def decorator(func):
        @wraps(func)
        async def wrapper(bot, event, *args, **kwargs):
            text = event.get_plaintext().strip()
            
            # 长度验证
            if len(text) > max_length:
                await bot.send(event, f"输入过长，最多 {max_length} 字符")
                return
            
            # 防止命令注入
            if re.search(r'[;<>&|`$]', text):
                await bot.send(event, "输入包含非法字符")
                return
            
            return await func(bot, event, *args, **kwargs)
        return wrapper
    return decorator

# 使用示例
@ctf_user.handle()
@validate_command_input(max_length=50)
async def handle_user_query(bot: Bot, event: Event):
    # 处理查询
    pass
```

---

## 6. 资源管理

### Selenium 资源管理改进
```python
from contextlib import contextmanager

@contextmanager
def create_browser():
    """上下文管理器确保浏览器正确关闭"""
    chrome_options = Options()
    chrome_options.set_capability('goog:loggingPrefs', {'performance': 'ALL'})
    chrome_options.add_argument('--headless')
    chrome_options.add_argument('--no-sandbox')
    chrome_options.add_argument('--disable-dev-shm-usage')
    
    browser = webdriver.Chrome(options=chrome_options)
    try:
        yield browser
    finally:
        try:
            browser.quit()
        except Exception as e:
            logger.error(f"关闭浏览器失败: {e}")

def login_and_update_credentials():
    """使用上下文管理器的登录函数"""
    with create_browser() as browser:
        try:
            browser.get('https://www.qsnctf.com/#/login')
            # ... 登录逻辑 ...
            return True
        except Exception as e:
            logger.error(f"登录过程中出错: {e}")
            return False
```

---

## 7. 日志安全

### 避免敏感信息泄露
```python
import logging

class SensitiveDataFilter(logging.Filter):
    """过滤敏感数据"""
    
    SENSITIVE_PATTERNS = [
        (r'Bearer\s+[A-Za-z0-9\-_]+\.[A-Za-z0-9\-_]+\.[A-Za-z0-9\-_]+', 'Bearer [REDACTED]'),
        (r'api_key["\']?\s*[:=]\s*["\']?[\w\-]+', 'api_key=[REDACTED]'),
        (r'password["\']?\s*[:=]\s*["\']?[\w\-]+', 'password=[REDACTED]'),
    ]
    
    def filter(self, record):
        message = record.getMessage()
        for pattern, replacement in self.SENSITIVE_PATTERNS:
            message = re.sub(pattern, replacement, message)
        record.msg = message
        return True

# 添加过滤器
logger.addFilter(SensitiveDataFilter())
```

---

## 8. 错误处理统一化

### 创建错误处理装饰器
```python
from functools import wraps

def handle_api_errors(error_message: str = "操作失败"):
    """统一的 API 错误处理"""
    def decorator(func):
        @wraps(func)
        async def wrapper(bot, event, *args, **kwargs):
            try:
                return await func(bot, event, *args, **kwargs)
            except requests.Timeout:
                await bot.send(event, "请求超时，请稍后重试")
                logger.error(f"{func.__name__} 请求超时")
            except requests.RequestException as e:
                await bot.send(event, f"{error_message}，网络错误")
                logger.error(f"{func.__name__} 网络错误: {e}")
            except Exception as e:
                await bot.send(event, f"{error_message}，请联系管理员")
                logger.exception(f"{func.__name__} 未知错误: {e}")
        return wrapper
    return decorator

# 使用示例
@handle_api_errors(error_message="查询失败")
async def handle_user_query(bot: Bot, event: Event):
    # 处理逻辑
    pass
```

---

## 9. 依赖项固定

### 创建 requirements.txt
```txt
# Web Framework
nonebot2==2.2.0
nonebot-adapter-onebot==2.4.0

# AI APIs
openai==1.12.0

# HTTP Clients
requests==2.31.0
httpx==0.26.0

# Web Automation
selenium==4.17.0
webdriver-manager==4.0.1

# Configuration
python-dotenv==1.0.0
pydantic==2.5.3

# Security
cryptography==42.0.0

# Utilities
Pillow==10.2.0
```

### 安装命令
```bash
pip install -r requirements.txt
```

---

## 10. 部署清单

### Docker 部署

**`Dockerfile`**
```dockerfile
FROM python:3.10-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    curl \
    chromium \
    chromium-driver \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖文件
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用代码
COPY . .

# 创建必要的目录
RUN mkdir -p test plugins/tupian

# 设置环境变量
ENV PYTHONUNBUFFERED=1

# 运行应用
CMD ["python", "-m", "nonebot"]
```

**`docker-compose.yml`**
```yaml
version: '3.8'

services:
  qsnctf-bot:
    build: .
    container_name: saki_bot
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - ./plugins:/app/plugins
      - ./data:/app/data
      - ./logs:/app/logs
    networks:
      - bot-network

  redis:
    image: redis:7-alpine
    container_name: saki_redis
    restart: unless-stopped
    volumes:
      - redis-data:/data
    networks:
      - bot-network

networks:
  bot-network:
    driver: bridge

volumes:
  redis-data:
```

---

## 实施优先级

### P0 - 立即修复（1天内）
1. ✅ 移除硬编码的 API 密钥
2. ✅ 添加 .gitignore 保护敏感文件
3. ✅ 启用 SSL 验证

### P1 - 高优先级（1周内）
4. 加密凭据文件
5. 实现配置管理系统
6. 添加输入验证

### P2 - 中优先级（2周内）
7. 改进资源管理
8. 统一错误处理
9. 安全日志过滤

### P3 - 低优先级（1个月内）
10. Docker 容器化
11. 持久化层实现
12. 监控告警系统

---

## 验证清单

部署前请确认：

- [ ] 所有 API 密钥已移至环境变量
- [ ] .env 文件已添加到 .gitignore
- [ ] 凭据文件已加密
- [ ] SSL 验证已启用
- [ ] 文件权限已正确设置（600）
- [ ] 日志不包含敏感信息
- [ ] 输入验证已实施
- [ ] 错误处理已完善
- [ ] 依赖项版本已固定
- [ ] 容器化配置已测试

---

**最后更新**: 2025-11-05  
**安全等级**: 中风险 → 低风险（实施后）
