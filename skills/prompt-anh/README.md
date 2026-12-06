# Hướng Dẫn Sử Dụng Skill: Prompt ảnh (`prompt-anh`)

> Gói skill chuẩn tạo prompt ảnh chân dung giữ nguyên 100% khuôn mặt từ ảnh gốc (`identity-portrait-prompt`), sử dụng ngôn ngữ thời trang & nhiếp ảnh biên tập an toàn để tránh bộ lọc AI trên Gemini và ChatGPT.

## 1. Cấu trúc thư mục

```text
skills/prompt-anh/
├── SKILL.md                         # File định nghĩa Skill chuẩn (YAML Frontmatter + Quy trình 3 tầng)
├── README.md                        # Tài liệu hướng dẫn cài đặt và sử dụng nhanh
└── references/
    └── editorial-lexicon.md         # Bảng từ điển chuyển ngữ thời trang & nhiếp ảnh an toàn
```

## 2. Cách cài đặt & sử dụng

- **Trên Antigravity / Claude / Gemini / Các nền tảng hỗ trợ Agent Skills (`SKILL.md`):**
  Sao chép thư mục `skills/prompt-anh/` vào thư mục quản lý skills của bạn (ví dụ `.agents/skills/prompt-anh/`, `~/.gemini/antigravity/skills/prompt-anh/`, `.claude/skills/prompt-anh/` hoặc nạp trực tiếp file `SKILL.md` vào Gem / Custom GPT).
- **Cách kích hoạt:**
  Tải ảnh chân dung mẫu lên trước, sau đó nhập yêu cầu bằng tiếng Việt (ví dụ: *"Viết prompt ảnh giữ nguyên mặt ảnh mẫu, mặc váy dạ hội lụa đỏ xẻ tà đứng trên ban công buổi tối"*), AI sẽ tự động áp dụng cấu trúc 3 tầng và bộ từ vựng an toàn trong gói skill này.
