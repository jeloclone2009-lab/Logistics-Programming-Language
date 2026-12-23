# Logistics Standard Library Index

All standard library modules live in [`std/`](../std/) and are imported relative to your `.truck` file (or via `-I<dir>`).

## Core & Data Structures

| Module | Purpose | Key Functions |
| :--- | :--- | :--- |
| `std/io.truck` | Console & file I/O | `report`, `eprint`, `print_int`, `read_file`, `write_file` |
| `std/str.truck` | String helpers | `str_empty`, `str_eq`, `str_concat`, `str_slice`, `str_from_int`, `str_find`, `str_to_cstr`, `str_from_cstr`, `str_drop` |
| `std/buf.truck` | Growable byte/string buffer | `buf_new`, `buf_reserve`, `buf_push_byte`, `buf_push_str`, `buf_push_int`, `buf_finish`, `buf_free` |
| `std/sys.truck` | Process & CLI arguments | `arg`, `run`, `quit` |
| `std/list_int.truck` | Dynamic `int` list | `listint_new`, `listint_push`, `listint_get`, `listint_set`, `listint_free` |
| `std/list_str.truck` | Dynamic `str` list | `liststr_new`, `liststr_push`, `liststr_get`, `liststr_set`, `liststr_free` |
| `std/list_ptr.truck` | Dynamic `ptr<byte>` list | `listptr_new`, `listptr_push`, `listptr_get`, `listptr_set`, `listptr_free` |
| `std/time.truck` | Clocks, dates, timers | `time_now`, `time_mono`, `time_epoch`, `timer_start`, `timer_ns`, `timer_us`, `timer_ms`, `timer_secs` |

## Networking, Web & Formats

| Module | Purpose | Key Functions |
| :--- | :--- | :--- |
| `std/net.truck` | TCP sockets | `net_resolve`, `net_connect`, `net_set_timeout`, `net_send_all`, `net_recv_some`, `net_close`, `net_resp_drop` |
| `std/http.truck` | HTTP/1.1 client | `http_parse_url`, `http_request`, `http_roundtrip`, `http_chunk_decode`, `http_url_drop` |
| `std/curl.truck` | HTTPS via libcurl | `https_roundtrip` |
| `std/web.truck` | Unified `http://` & `https://` client | `web_request`, `web_get`, `web_get_h`, `web_post`, `web_post_h`, `web_put`, `web_delete` |
| `std/html.truck` | Pure-Logistics HTML parser | `html_new`, `html_kid`, `html_has_word`, `html_is_void`, `html_is_rawtext`, `html_ci_eq`, `html_lower` |
| `std/json.truck` | RFC 8259 JSON parser & encoder | `json_parse`, `json_try`, `json_get`, `json_at`, `json_get_str`, `json_get_int`, `json_get_num`, `json_get_bool`, `json_obj_new`, `json_obj_set`, `json_arr_new`, `json_arr_push`, `json_encode`, `json_encode_pretty`, `json_free` |

## Graphics & Video

| Module | Purpose | Key Functions |
| :--- | :--- | :--- |
| `std/sdl2.truck` | SDL2 window & rendering | `sdl_init`, `sdl_quit`, `sdl_open`, `sdl_renderer`, `sdl_color`, `sdl_close`, `sdl_error`, `sdl_video_driver` |
| `video/` | TRUCKFRAME rasterizer & H.264/AAC pipeline | See [`video/SPEC.md`](../video/SPEC.md) |

## Numerics, Parallelism & ML (v1.8)

| Module | Purpose | Key Functions |
| :--- | :--- | :--- |
| `std/numerics/scalar.truck` | Scalar math (libm `f64`/`f32`, FMA) | `math_abs`, `math_min`, `math_max`, `math_clamp`, `math_fma`, `math_round`, `math_floor`, `math_ceil` |
| `std/numerics/linalg.truck` | Strided views & matrix ops | `la_mat`, `la_mat_strided`, `la_mat_transpose`, `la_mat_range`, `la_mat_get`, `la_mat_set`, `la_mat_fill`, `la_mat_zero` |
| `std/numerics/tensor.truck` | Dtype-tagged tensors & views | `ten_new`, `ten_from_f64`, `ten_from_f32`, `ten_materialize`, `ten_clone`, `ten_release`, `ten_dim`, `ten_itemsize` |
| `std/numerics/quant.truck` | INT8/INT4 quantization | `qt_scale_i8`, `qt_scale_i4`, `qt_quantize_f32_i8`, `qt_dequantize_i8_f32`, `qt_dot_i8_i32`, `qt_matvec_i8_i32`, `qt_matmul_i8_i32` |
| `std/parallel.truck` | Threads, atomics, sync, parallel-for (`-lm -l:libatomic.so.1`) | `par_cores`, `par_set_workers`, `par_workers`, `par_spawn`, `par_join`, `par_for_chunks`, `par_reduce_sum`, `par_reduce_mean` |
| `std/ml/autodiff.truck` | Reverse-mode tape autodiff | `ml_tape_new`, `ml_tape_free`, `ml_tape_reset`, `ml_tape_alloc`, `ml_tape_param`, `ml_tape_vec`, `ml_zero_vec` |
| `std/ml/losses.truck` | Loss functions & softmax | `ml_mse`, `ml_mae`, `ml_bce`, `ml_softmax`, `ml_log_softmax`, `ml_softmax_ce`, `ml_nll`, `ml_cce` |
| `std/ml/optimizers.truck` | Optimizers & grad clipping | `ml_opt_sgd`, `ml_opt_momentum`, `ml_opt_rmsprop`, `ml_opt_adam`, `ml_opt_adamw`, `ml_clip_grads` |
| `std/ml/training.truck` | RNG, init, shuffle, memory stats | `ml_rng_next`, `ml_rng_f32`, `ml_init_uniform`, `ml_shuffle`, `ml_argmax`, `ml_mem_params`, `ml_mem_training` |
| `std/ml/checkpoint.truck` | `TRCK` v1 model checkpoints | `ml_ckpt_save`, `ml_ckpt_save_full`, `ckpt_magic_ok`, `ckpt_hash` |
