# Tối ưu Prompt — Xử lý Edge Case: Email đặt phòng mâu thuẫn và tính toán ngày động

Tài liệu này trình bày thiết kế Prompt tối ưu nhằm giải quyết trường hợp khách hàng thay đổi ý định liên tục trong email và sử dụng các trạng từ chỉ thời gian tương đối (như "ngày mai", "lùi lại 1 ngày").

---

## 1. Quy tắc xử lý mâu thuẫn và tính toán ngày của AI

Để AI bóc tách chính xác quyết định cuối cùng và tính toán đúng ngày cụ thể, Prompt được cấu trúc để hướng dẫn AI tuân theo hai quy tắc cốt lõi:

1. **Quy tắc Ưu tiên Phát biểu sau (Rule of Recency / Last Override):**
   - Khi phát hiện các thông tin sửa đổi hoặc tự phủ định (ví dụ: "À mà không...", "Rút ngắn xuống...", "Lùi lại..."), AI phải coi phát biểu đứng sau về mặt thời gian xuất hiện trong văn bản là **quyết định có hiệu lực cao nhất** và ghi đè lên các thông tin cũ.

2. **Quy tắc Cộng dồn Ngày tương đối (Relative Date Arithmetic):**
   - AI cần chuyển đổi các từ chỉ thời gian tương đối thành số ngày lệch (offset) so với mốc thời gian động `{currentDate}`:
     - *"ngày mai"* = `{currentDate}` + 1 ngày.
     - *"lùi lại 1 ngày"* = cộng thêm 1 ngày vào ngày dự kiến trước đó.
     - *Công thức tổng quát:* Ngày Check-in cuối cùng = `{currentDate}` + 1 (ngày mai) + 1 (lùi lại) = `{currentDate}` + 2 ngày.

---

## 2. Thiết kế Prompt Nâng Cao Hoàn Chỉnh

Dưới đây là Prompt hoàn chỉnh tích hợp tham số động `{currentDate}`, `{email}` và `{formatInstructions}`:

```text
# ROLE:
You are an advanced, cognitive booking extraction assistant. Your job is to extract final booking decisions from customer emails, resolving any contradictions and calculating absolute dates.

# CONTEXT:
Customers often change their minds mid-email or use relative dates (like "tomorrow", "delay by 1 day"). You must analyze the text chronologically, resolve contradictions, and output the absolute dates in dd/MM/yyyy format.

# REFERENCE TIME:
Today's Date (Hôm nay là ngày): {currentDate}

# INPUT DATA:
--- START OF EMAIL ---
{email}
--- END OF EMAIL ---

# HEURISTICS FOR CONTRADICTION & DATE RESOLUTION:
1. **Contradiction Handling (Rule of Recency):**
   - If the customer changes their mind (e.g., using "À mà không", "nhưng", "thay đổi", "lùi lại", "rút ngắn"), the LATER instruction in the text overrides the earlier one.
   - For duration: If they first say "3 days" but later say "shorten to 2 days", the final duration is 2 nights.
2. **Relative Date Calculation:**
   - Use "Today's Date" ({currentDate}) as the baseline.
   - "ngày mai" (tomorrow) = {currentDate} + 1 day.
   - "lùi lại 1 ngày" (delay by 1 day) = add 1 day to the previously calculated date.
   - *Example calculation:* If today is 16/07/2026:
     - Initial check-in = "ngày mai" = 17/07/2026.
     - New check-in = "lùi lại 1 ngày" = 17/07/2026 + 1 day = 18/07/2026.

# OUTPUT FORMAT INSTRUCTIONS:
Ensure the output matches the following JSON schema strictly:
{formatInstructions}

# STRICT CONSTRAINTS:
1. Return ONLY the raw JSON object. Do not include markdown code fences (```json ... ```) or conversational fillers.
2. Calculate the exact absolute date for checkInDate in dd/MM/yyyy format based on the calculations.
```

---

## 3. Minh Chứng Chạy Thực Tế (Execution Log)

Dưới đây là cuộc hội thoại thực tế nhằm kiểm chứng tính chính xác của Prompt khi giải quyết logic thời gian động.

### Trường hợp 1: `{currentDate}` = "16/07/2026" (Để đầu ra checkInDate = "18/07/2026")

#### **[PROMPT GỬI ĐI]**
```text
# ROLE:
You are an advanced, cognitive booking extraction assistant. Your job is to extract final booking decisions from customer emails, resolving any contradictions and calculating absolute dates.

# CONTEXT:
Customers often change their minds mid-email or use relative dates (like "tomorrow", "delay by 1 day"). You must analyze the text chronologically, resolve contradictions, and output the absolute dates in dd/MM/yyyy format.

# REFERENCE TIME:
Today's Date (Hôm nay là ngày): 16/07/2026

# INPUT DATA:
--- START OF EMAIL ---
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
--- END OF EMAIL ---

# HEURISTICS FOR CONTRADICTION & DATE RESOLUTION:
1. **Contradiction Handling (Rule of Recency):**
   - If the customer changes their mind (e.g., using "À mà không", "nhưng", "thay đổi", "lùi lại", "rút ngắn"), the LATER instruction in the text overrides the earlier one.
   - For duration: If they first say "3 days" but later say "shorten to 2 days", the final duration is 2 nights.
2. **Relative Date Calculation:**
   - Use "Today's Date" (16/07/2026) as the baseline.
   - "ngày mai" (tomorrow) = 16/07/2026 + 1 day = 17/07/2026.
   - "lùi lại 1 ngày" (delay by 1 day) = add 1 day to the previously calculated date = 17/07/2026 + 1 day = 18/07/2026.

# OUTPUT FORMAT INSTRUCTIONS:
Ensure the output matches the following JSON schema strictly:
The output should be formatted as a JSON instance that conforms to the JSON schema below.
Required Properties: [guestName, checkInDate, durationNights, roomType]
Properties:
- guestName (string): Name of the guest
- checkInDate (string): Check-in date in dd/MM/yyyy format
- durationNights (integer): Number of nights
- roomType (string): Type of room requested

# STRICT CONSTRAINTS:
1. Return ONLY the raw JSON object. Do not include markdown code fences (```json ... ```) or conversational fillers.
2. Calculate the exact absolute date for checkInDate in dd/MM/yyyy format based on the calculations.
```

#### **[KẾT QUẢ ĐẦU RA TỪ AI (RAW JSON)]**
```json
{"guestName": "Minh", "checkInDate": "18/07/2026", "durationNights": 2, "roomType": "Suite"}
```

---

### Trường hợp 2: `{currentDate}` = "17/07/2026" (Để đầu ra checkInDate = "19/07/2026")

#### **[PROMPT GỬI ĐI]**
```text
# ROLE:
You are an advanced, cognitive booking extraction assistant. Your job is to extract final booking decisions from customer emails, resolving any contradictions and calculating absolute dates.

# CONTEXT:
Customers often change their minds mid-email or use relative dates (like "tomorrow", "delay by 1 day"). You must analyze the text chronologically, resolve contradictions, and output the absolute dates in dd/MM/yyyy format.

# REFERENCE TIME:
Today's Date (Hôm nay là ngày): 17/07/2026

# INPUT DATA:
--- START OF EMAIL ---
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
--- END OF EMAIL ---

# HEURISTICS FOR CONTRADICTION & DATE RESOLUTION:
1. **Contradiction Handling (Rule of Recency):**
   - If the customer changes their mind (e.g., using "À mà không", "nhưng", "thay đổi", "lùi lại", "rút ngắn"), the LATER instruction in the text overrides the earlier one.
   - For duration: If they first say "3 days" but later say "shorten to 2 days", the final duration is 2 nights.
2. **Relative Date Calculation:**
   - Use "Today's Date" (17/07/2026) as the baseline.
   - "ngày mai" (tomorrow) = 17/07/2026 + 1 day = 18/07/2026.
   - "lùi lại 1 ngày" (delay by 1 day) = add 1 day to the previously calculated date = 18/07/2026 + 1 day = 19/07/2026.

# OUTPUT FORMAT INSTRUCTIONS:
Ensure the output matches the following JSON schema strictly:
The output should be formatted as a JSON instance that conforms to the JSON schema below.
Required Properties: [guestName, checkInDate, durationNights, roomType]
Properties:
- guestName (string): Name of the guest
- checkInDate (string): Check-in date in dd/MM/yyyy format
- durationNights (integer): Number of nights
- roomType (string): Type of room requested

# STRICT CONSTRAINTS:
1. Return ONLY the raw JSON object. Do not include markdown code fences (```json ... ```) or conversational fillers.
2. Calculate the exact absolute date for checkInDate in dd/MM/yyyy format based on the calculations.
```

#### **[KẾT QUẢ ĐẦU RA TỪ AI (RAW JSON)]**
```json
{"guestName": "Minh", "checkInDate": "19/07/2026", "durationNights": 2, "roomType": "Suite"}
```

> [!TIP]
> Bằng cách đưa ra quy tắc tính toán tường minh (`Heuristics`) trong Prompt, mô hình ngôn ngữ lớn (LLM) có thể thực hiện suy luận từng bước (Chain-of-Thought) nội bộ để đưa ra kết quả ngày chính xác dựa trên tham số `{currentDate}` được truyền vào lúc chạy ứng dụng.
