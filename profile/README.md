# Ngôn ngữ Lập trình Zek (`v1.0.0`)

**Zek** (`Zek Edition 2026`) là ngôn ngữ lập trình hệ thống kiểu tĩnh mạnh (*strongly statically typed systems language*), được xây dựng **100% thuần Zek** từ trình biên dịch tự host `zekc`, trình quản lý gói `keg`, bộ công cụ phát triển, trình dựng website cho tới bộ kiểm thử — không phụ thuộc trình thông dịch ngoài.

---

## Điểm nổi bật của Zek `v1.0.0`

- **100% Thuần Zek (*Fully Self-Hosted*):** Trình biên dịch `zekc` tự biên dịch bất động `stage2.c == stage3.c` khớp từng byte SHA-256, đi kèm trọn bộ công cụ và kiểm thử viết hoàn toàn bằng Zek.
- **An toàn bộ nhớ với NLL không GC:** Sở hữu duy nhất (*affine ownership*), di chuyển tường minh `move(...)`, mượn `borrow(...)` / `borrow_mut(...)` (`ref_*` / `mutref_*`), thời hạn phi từ vựng (**NLL** — *Non-Lexical Lifetimes*) và giải phóng tất định (*deterministic drop*) trên mọi đường thoát kể cả `?` và bẫy runtime.
- **Đồng thời an toàn & bất đồng bộ:** Tự động dẫn xuất `Send` / `Sync` tại thời điểm biên dịch (hỗ trợ `impl !Send`, `impl !Sync`), hàm bất đồng bộ `async fn` / `.await` / `block_on`, cùng runtime đa luồng C11/POSIX dùng *generational handle* 64-bit.
- **Đa hình tĩnh & phân phối động:** Generics đơn hình hóa tĩnh (*static monomorphization*), `trait` / `impl`, và đối tượng trait động `dyn Trait` (`dyn_box`, `as dyn`, `ref_dyn`, `mutref_dyn`) sạch bộ nhớ dưới ASan + UBSan.
- **Đa backend LLVM IR & WebAssembly:** Sinh mã C11, LLVM IR (`zekc emit-ll`, tối ưu LTO) và mục tiêu `wasm32-unknown-unknown` (`ZEK_TARGET=wasm32`) dùng `@llvm.wasm.trap()`.
- **Chuỗi công cụ đồng bộ thuần Zek:** `zekc`, `keg` (`Keg.toml` / `Keg.lock`), `zekup`, `zekfmt`, `zeklint`, `zekdoc`, `zek-lsp`, `zektest`, `zekub` (kiểm định UB 22/22 ca), `zekbench`.

---

## Ví dụ nhanh (`Keg.toml` & `src/main.zek`)

**`Keg.toml`**

```toml
[package]
name = "hello_zek"
version = "0.1.0"
entry = "src/main.zek"

[dependencies]
```

**`src/main.zek`**

```zek
module src.main;

fn parse_port(val: i32) -> Result<i32, String> {
    if val <= 0 || val > 65535 {
        return Result::Err(String::from("invalid-port"))
    }
    return Result::Ok(val)
}

fn check_port(raw: i32) -> Result<i32, String> {
    let port := parse_port(raw)?;
    return Result::Ok(port)
}

fn main() -> i32 {
    let res := check_port(8080);
    let out := match res {
        Ok(p) => p,
        Err(_e) => 0,
    };
    if out == 8080 {
        return 0
    }
    return 1
}
```

---

## Hệ sinh thái Kho lưu trữ

| Kho lưu trữ | Mô tả | Liên kết |
| --- | --- | --- |
| **`zek-lang/zek`** | Trình biên dịch tự host `zekc`, thư viện chuẩn `std/`, runtime và bộ công cụ sản xuất | [github.com/zek-lang/zek](https://github.com/zek-lang/zek) |
| **`zek-lang/website`** | Trang chủ, tài liệu *The Zek Book*, đặc tả ngôn ngữ, hướng dẫn từ Rust và trình dựng `sitegen.zek` | [github.com/zek-lang/website](https://github.com/zek-lang/website) |
| **`zek-lang/examples`** | 6 dự án mẫu chuẩn `Keg.toml` kèm trình kiểm tra thuần Zek `check_examples.zek` | [github.com/zek-lang/examples](https://github.com/zek-lang/examples) |

---

## Giấy phép

Toàn bộ dự án Zek Language được phát hành theo giấy phép kép **`MIT OR Apache-2.0`**.
Bạn có thể chọn tuân theo [MIT License](https://github.com/zek-lang/zek/blob/main/LICENSE-MIT) hoặc [Apache License 2.0](https://github.com/zek-lang/zek/blob/main/LICENSE-APACHE).
