1. Phân tích nguyên nhân kỹ thuật: Stdio Pollution

Với MCP Stdio Transport, stdin/stdout không còn đơn thuần là console nữa mà trở thành kênh giao tiếp dữ liệu của MCP.

Luồng đúng phải có dạng:

MCP Client (Claude Desktop)
        │
        │ stdin
        ▼
   MCP Server
        │
        │ stdout
        ▼
MCP Client

Dữ liệu trên stdout phải là các message JSON-RPC hợp lệ.

Ví dụ:

{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}

Sau đó server trả về JSON-RPC tương ứng.

Vấn đề xảy ra khi Spring Boot in Banner

Nếu System.out chứa:

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
...

thì Claude Desktop nhận được đại loại:

  .   ____ ...
{"jsonrpc":"2.0","id":1,...}

Client đang chờ JSON-RPC message, nhưng byte đầu tiên lại là ký tự của ASCII Banner.

Vì vậy parser JSON-RPC gặp:

Unexpected token

và đóng connection.

Không chỉ Banner

Nguyên tắc quan trọng hơn là:

Bất kỳ thứ gì ghi vào stdout đều có thể phá vỡ MCP Stdio.

Ví dụ:

System.out.println("Connecting database...");

hoặc:

INFO Starting LogisticsMcpServerApplication
DEBUG Connecting PostgreSQL...
ERROR Connection timeout

đều có thể bị MCP Client coi như một phần của protocol message.

Do đó:

stdout = MCP protocol only
stderr = logs / diagnostics

Đây là nguyên tắc cốt lõi của Stdio MCP.
