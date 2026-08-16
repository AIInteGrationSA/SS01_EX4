# Bài 4: Thực hành cấu hình - Cài đặt Hybrid AI Runtime

## 1. File `build.gradle`

```gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.5'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.rikkei'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

ext {
    springAiVersion = '1.0.9'
}

dependencies {
    implementation platform("org.springframework.ai:spring-ai-bom:${springAiVersion}")

    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

Trong đó:

- `spring-ai-bom` dùng để quản lý đồng bộ version các dependency của Spring AI.
- `spring-ai-starter-model-ollama` dùng cho môi trường local chạy Ollama.
- `spring-ai-starter-model-openai` dùng để kết nối OpenRouter vì OpenRouter tương thích chuẩn OpenAI API.

## 2. File `application.properties`

```properties
spring.application.name=hybrid-ai-runtime
spring.profiles.active=local
```

File này đặt profile mặc định là `local`. Khi chạy bình thường, ứng dụng sẽ tự dùng cấu hình Ollama local.

## 3. File `application-local.properties`

```properties
spring.ai.model.chat=ollama
spring.ai.model.embedding=none

spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
```

Ý nghĩa:

- `spring.ai.model.chat=ollama` chọn Ollama làm ChatModel khi profile `local` được kích hoạt.
- `spring.ai.ollama.base-url=http://localhost:11434` trỏ đến Ollama local.
- `spring.ai.ollama.chat.options.model=qwen2.5-coder:7b` chọn model Qwen chạy local.
- `spring.ai.model.embedding=none` tắt embedding auto-configuration vì bài này chỉ yêu cầu chat model.

Trước khi chạy local, cần đảm bảo Ollama đã có model:

```bash
ollama pull qwen2.5-coder:7b
```

## 4. File `application-cloud.properties`

```properties
spring.ai.model.chat=openai
spring.ai.model.embedding=none

spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

Ý nghĩa:

- `spring.ai.model.chat=openai` chọn OpenAI-compatible ChatModel.
- `spring.ai.openai.base-url=https://openrouter.ai/api/v1` trỏ Spring AI OpenAI starter sang OpenRouter.
- `spring.ai.openai.api-key=${OPENROUTER_API_KEY}` lấy API key từ biến môi trường, không ghi cứng trong source code.
- `spring.ai.openai.chat.options.model=google/gemini-2.5-flash` chọn model Gemini 2.5 Flash thông qua OpenRouter.

## 5. Cách chạy ứng dụng với profile cloud

Trước tiên, thiết lập API key bằng biến môi trường.

Trên Windows PowerShell:

```powershell
$env:OPENROUTER_API_KEY="your_openrouter_api_key"
.\gradlew.bat bootRun --args='--spring.profiles.active=cloud'
```

Trên macOS/Linux:

```bash
export OPENROUTER_API_KEY="your_openrouter_api_key"
./gradlew bootRun --args='--spring.profiles.active=cloud'
```

Có thể chạy bằng biến môi trường profile:

```bash
SPRING_PROFILES_ACTIVE=cloud ./gradlew bootRun
```

Khi profile là `cloud`, Spring Boot sẽ nạp `application-cloud.properties` và dùng OpenRouter thay vì Ollama.

## 6. Kết luận

Cấu hình trên cho phép một dự án Spring Boot sử dụng Hybrid AI Runtime:

- Development/Testing: dùng Ollama local với `qwen2.5-coder:7b`.
- Staging/Production: dùng OpenRouter gọi `google/gemini-2.5-flash`.
- Việc chuyển đổi runtime chỉ cần đổi Spring Profile, không cần sửa mã nguồn Java.
"# SS01_EX4" 
