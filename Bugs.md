# 1. Lỗi phiên bản win 32 khi build scss:
Copy thư mục đó rồi bỏ vô http://stackoverflow.com/questions/31301582/task-runner-explorer-cant-load-tasks/31444245
# 2. Lỗi thiếu promise class khi chạy postcss:
Thêm var Promise = require('es6-promise').Promise; //https://www.drupal.org/node/2695765 vào đầu trang gulefile.js