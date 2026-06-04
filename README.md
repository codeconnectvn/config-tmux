# STEP1

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

# STEP 2

```bash
nano ~/.tmux.conf
```

# STEP 3

```bash
~/.tmux/plugins/tpm/bin/install_plugins
```

# TMUX.CONF

```bash
# ==============================================================================
#                 TMUX CONFIGURATION - FULLY UPGRADED FOR DEVS
# ==============================================================================
# Bản nâng cấp toàn diện: Vim-like keybindings, Tự động lưu Session, Đo CPU/RAM
# Cách áp dụng: Sao chép toàn bộ file này dán vào ~/.tmux.conf
# ==============================================================================

# ==========================================
# 1. Cấu hình cơ bản & Sức mạnh hệ thống
# ==========================================
# Hỗ trợ hiển thị đúng màu sắc (True Color) - Cực kỳ quan trọng cho Vim/Neovim
set -g default-terminal "xterm-256color"
set-option -ga terminal-overrides ",xterm-256color:Tc"

set -g mouse on               # Bật chuột (vẫn giữ để linh hoạt cuộn khi cần)
set -g history-limit 50000    # Tăng hàng đợi lưu trữ câu lệnh lên 50k dòng để tra log

# Đổi phím Prefix từ Ctrl+b mặc định sang Ctrl+a (Dễ bấm, đỡ mỏi tay trái)
set -g prefix C-a
unbind C-b
bind C-a send-prefix

# Giảm độ trễ khi bấm Esc về 0 (Bắt buộc nếu code bằng Vim/Neovim để tránh bị khựng phím)
set -s escape-time 0

# Đếm số thứ tự Tab (Window) và Ô (Pane) từ số 1 (Dễ bấm cụm phím số trên bàn phím)
set -g base-index 1
setw -g pane-base-index 1
set -g renumber-windows on    # Tự động sắp xếp, đánh lại số thứ tự khi có Tab bị tắt

# Tự động cập nhật thanh trạng thái mỗi 5 giây
set -g status-interval 5

# Reload nhanh file cấu hình Tmux bằng phím: Prefix + r (Ctrl+a rồi bấm r)
bind r source-file ~/.tmux.conf \; display " Tmux Config Reloaded! "

# ==========================================
# 2. Chia màn hình & Quản lý Tab (Workspace)
# ==========================================
# Chia màn hình trực quan và TỰ ĐỘNG giữ nguyên thư mục đang đứng (-c)
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"
unbind '"'
unbind %

# Tạo Tab mới tự động giữ nguyên thư mục hiện tại
bind c new-window -c "#{pane_current_path}"
bind t new-window -c "#{pane_current_path}"

# Chuyển đổi giữa các Tab cực nhanh bằng Alt + Số (Alt+1, Alt+2, Alt+3...)
bind -n M-1 select-window -t 1
bind -n M-2 select-window -t 2
bind -n M-3 select-window -t 3
bind -n M-4 select-window -t 4
bind -n M-5 select-window -t 5

# ==========================================
# 3. Phím tắt Vim-like (Chuẩn Dev)
# ==========================================
# Di chuyển giữa các ô (Pane) bằng các phím h, j, k, l (Chuẩn Vim) thay vì phím mũi tên
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# Co giãn kích thước khung (Resize) bằng cách giữ Prefix + Shift + H/J/K/L
bind -r H resize-pane -L 5
bind -r J resize-pane -D 5
bind -r K resize-pane -U 5
bind -r L resize-pane -R 5

# Bật chế độ Copy-paste bằng bàn phím kiểu Vim (Prefix + [ để vào mode cuộn trang)
setw -g mode-keys vi
bind-key -T copy-mode-vi v send-keys -X begin-selection             # Nhấn 'v' để bắt đầu bôi đen
bind-key -T copy-mode-vi y send-keys -X copy-selection-and-cancel  # Nhấn 'y' để copy và thoát

# ==========================================
# 4. Giao diện & Thanh trạng thái (Tối giản)
# ==========================================
# Màu sắc tổng thể thanh Status (Trong suốt theo nền Terminal, chữ trắng)
set -g status-style bg=default,fg=white

# Định dạng hiển thị các Tab bên trái
set -g window-status-format "#[fg=colour244]#I:#W"
set -g window-status-current-format "#[fg=colour4,bold] #I:#W⧉ "

# Viền giữa các ô (Pane border) tinh tế, gọn gàng, không chói mắt
set -g pane-border-style fg=colour238
set -g pane-active-border-style fg=colour4

# Tên ô (Pane) hiển thị thanh thoát ở góc dưới mỗi khung
set -g pane-border-status bottom
set -g pane-border-format " #[fg=colour4,bold] #P: #W #[default] "

# ==========================================
# 5. Quản lý Plugin qua TPM (Tmux Plugin Manager)
# ==========================================
# Khai báo danh sách các plugin cài đặt
set -g @plugin 'tmux-plugins/tpm'                  # Plugin gốc bắt buộc phải có
set -g @plugin 'tmux-plugins/tmux-sensible'         # Cấu hình chung tối ưu sẵn từ cộng đồng

# Bộ đôi tự động lưu và khôi phục Session khi tắt máy hoặc sập nguồn
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'

# Plugin đo đạc hiệu năng CPU, RAM theo thời gian thực
set -g @plugin 'samoshkin/tmux-plugin-sysstat'

# ------------------------------------------
# Cấu hình chi tiết cho từng Plugin
# ------------------------------------------
# Khôi phục trạng thái cho cả Vim/Neovim đang mở bên trong Tmux
set -g @resurrect-strategy-vim 'session'
set -g @resurrect-strategy-nvim 'session'

# Tự động khôi phục phiên làm việc ngay khi vừa bật Tmux lên
set -g @continuum-restore 'on'
set -g @continuum-save-interval '15' # Chu kỳ tự động lưu mỗi 15 phút

# Định dạng hiển thị CPU, RAM trên Status Bar
set -g @sysstat_cpu_view_tmpl '#[fg=colour2]CPU:#[default] #[fg=colour3]#{cpu.pused}#[default]'
set -g @sysstat_mem_view_tmpl '#[fg=colour4]RAM:#[default] #[fg=colour5]#{mem.pused}#[default]'

# Tích hợp thông số CPU, RAM và máy chủ vào thanh Status bên phải
set -g status-left "" # Xóa phần thừa bên trái cho rộng chỗ
set -g status-right-length 150
set -g status-right "#{sysstat_cpu} | #{sysstat_mem} | #[fg=colour2]💻 #H #[fg=colour3]🕒 %H:%M"

# CHÚ Ý QUAN TRỌNG: Dòng lệnh khởi chạy TPM này PHẢI luôn nằm ở ĐÁY cùng của file
run '~/.tmux/plugins/tpm/tpm'
```


