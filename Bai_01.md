# Giải bài tập: Cấu hình đa môi trường (Profiles) trong Spring Boot với Spring AI

## Lựa chọn tối ưu: Phương án B

**Phương án B** là lựa chọn chính xác và tối ưu nhất cho bài toán này. Phương án này tuân thủ chặt chẽ các best practice của Spring Boot về quản lý cấu hình và tận dụng hoàn hảo cơ chế Auto-Configuration của Spring AI.

### Phân tích chi tiết lý do chọn Phương án B:

*   **Tận dụng tối đa cơ chế Spring Profiles:** Việc phân tách rõ ràng cấu hình thành các file riêng biệt (`application-local.properties` và `application-cloud.properties`) giúp quản lý môi trường dễ dàng. Khi `spring.profiles.active=local`, Spring Boot chỉ load các cấu hình của Ollama. Khi chuyển sang môi trường Staging/Production, chỉ cần đổi active profile thành `cloud` (ví dụ thông qua biến môi trường `SPRING_PROFILES_ACTIVE=cloud`), ứng dụng sẽ tự động chuyển sang dùng Gemini qua OpenRouter.
*   **Tránh xung đột Bean (Bean Conflict):** Vì ở mỗi thời điểm (Profile), chỉ có một tập thuộc tính (hoặc của Ollama, hoặc của OpenAI) được nạp vào Environment. Cơ chế Auto-Configuration của Spring AI sẽ dựa vào đó để khởi tạo **duy nhất một bean** `ChatModel`. Nhờ vậy, lập trình viên có thể inject (`@Autowired`) interface `ChatModel` vào các service một cách an toàn mà không cần sửa đổi bất kỳ dòng code Java nào.
*   **Tính đóng gói và bảo mật:** Môi trường Local không cần biết đến cấu hình hay API Key của OpenRouter, giúp giảm thiểu rủi ro rò rỉ secret key hoặc lỗi thiếu biến môi trường trong quá trình phát triển.

---

## Phân tích lỗi và hạn chế của các phương án còn lại

### Phương án A: Gộp chung cấu hình (Lỗi kỹ thuật nghiêm trọng)

*   **Lỗi nạp chồng / Conflict Bean `ChatModel`:** Đây là lỗi chí mạng của phương án này. Khi gộp chung tất cả vào `application.properties`, Spring Boot sẽ nạp toàn bộ cấu hình của cả Ollama và OpenAI cùng một lúc. Cơ chế Auto-Configuration của Spring AI sẽ quét thấy cấu hình hợp lệ cho cả hai và tiến hành khởi tạo đồng thời 2 bean implement interface `ChatModel` (một cho Ollama, một cho OpenAI). Kết quả là khi ứng dụng chạy, quá trình Dependency Injection (DI) sẽ ném ra lỗi `NoUniqueBeanDefinitionException` làm sập (crash) ứng dụng.
*   **Thiếu linh hoạt & Bảo trì kém:** Dù bạn có khai báo `spring.profiles.active=local`, việc này không có tác dụng phân tách vì tất cả cấu hình đều nằm chung ở file gốc. Để chạy code ở Local, lập trình viên vẫn bắt buộc phải truyền biến môi trường `OPENROUTER_API_KEY`, nếu không Spring Boot có thể báo lỗi không resolve được placeholder `${...}`.

### Phương án C: Tự thiết lập key cấu hình riêng (Vi phạm yêu cầu đề bài)

*   **Cấu hình sai chuẩn Spring AI:** Spring AI định nghĩa sẵn các property key chuẩn để kích hoạt Auto-Configuration (ví dụ: `spring.ai.ollama.base-url`). Phương án C tự ý đổi thành các key như `spring.ai.ollama.url` và `spring.ai.openai.url`. Do sai key, Spring AI sẽ hoàn toàn bỏ qua các cấu hình này và không khởi tạo bất kỳ bean `ChatModel` nào.
*   **Buộc phải sửa đổi mã nguồn Java:** Cấu hình `spring.ai.active-model-type=ollama` là một key tự chế, không có ý nghĩa mặc định với Spring Boot hay Spring AI. Để hệ thống hiểu được cờ (flag) này, lập trình viên bắt buộc phải tự viết các class `@Configuration` trong Java, kết hợp với các annotation như `@ConditionalOnProperty` để tự khởi tạo bean thủ công. Điều này **vi phạm trực tiếp** yêu cầu của đề bài là: *"không cần sửa đổi bất kỳ dòng mã nguồn Java nào"*.