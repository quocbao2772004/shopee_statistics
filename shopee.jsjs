var tongDonHang = 0;
var tongTienTietKiem = 0;
var tongtienhang = 0;
var tongtienhangchuagiam = 0;
var tongSanPhamDaMua = 0;
var offset = 0;
var si = 20;
var LIST_TYPE = 3; // 0: tất cả, 1: chờ xác nhận, 2: đang giao, 3: đã giao/hoàn thành

function xemBaoCaoThongKe() {
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function () {
        if (this.readyState == 4) {
            if (this.status !== 200) {
                console.error("Không gọi được API, status =", this.status);
                inKetQuaCuoi(true);
                return;
            }

            var res;
            try {
                res = JSON.parse(this.responseText);
            } catch (e) {
                console.error("Lỗi parse JSON:", e);
                inKetQuaCuoi(true);
                return;
            }

            var data = res && res.data;
            if (!data) {
                console.error("Không có field data trong response:", res);
                inKetQuaCuoi(true);
                return;
            }

            // Shopee có thể đổi field, ưu tiên thử nhiều key
            var orders =
                (Array.isArray(data.details_list) && data.details_list) ||
                (Array.isArray(data.order_list) && data.order_list) ||
                (Array.isArray(data.orders) && data.orders) ||
                null;

            var nextOffset = typeof data.next_offset === "number" ? data.next_offset : -1;

            if (!orders || !Array.isArray(orders) || orders.length === 0) {
                console.warn("Không lấy được danh sách đơn hàng, data =", data);
                // Nếu ngay lần đầu mà đã không có đơn thì in kết quả và dừng
                inKetQuaCuoi(false);
                return;
            }

            tongDonHang += orders.length;

            orders.forEach(function (order) {
                if (!order || !order.info_card) return;

                var finalTotal = order.info_card.final_total;
                if (typeof finalTotal === "number") {
                    var t31 = finalTotal / 100000;
                    tongtienhang += t31;
                }

                var orderListCards = order.info_card.order_list_cards;
                if (!Array.isArray(orderListCards)) return;

                orderListCards.forEach(function (item) {
                    if (!item.product_info || !Array.isArray(item.product_info.item_groups)) return;

                    item.product_info.item_groups.forEach(function (itemGroups) {
                        if (!Array.isArray(itemGroups.items)) return;

                        itemGroups.items.forEach(function (data) {
                            if (!data) return;

                            var orderPrice = data.order_price;
                            var amount = data.amount;

                            if (typeof orderPrice === "number") {
                                var t5 = orderPrice / 100000;
                                tongtienhangchuagiam += t5;
                            }

                            if (typeof amount === "number") {
                                tongSanPhamDaMua += amount;
                            }
                        });
                    });
                });
            });

            if (nextOffset === -1) {
                // Hết dữ liệu
                inKetQuaCuoi(false);
            } else {
                offset = nextOffset; // dùng next_offset từ API thay vì cộng tay
                console.log(
                    "Đã thống kê được: " +
                        tongDonHang +
                        " đơn hàng. Đang lấy thêm dữ liệu.... offset = " +
                        offset
                );
                xemBaoCaoThongKe();
            }
        }
    };

    xhttp.open(
        "GET",
        "https://shopee.vn/api/v4/order/get_order_list?list_type=" +
            LIST_TYPE +
            "&offset=" +
            offset +
            "&limit=" +
            si,
        true
    );
    xhttp.send();
}

function inKetQuaCuoi(errorMode) {
    if (tongDonHang === 0) {
        console.log("================================");
        console.log(
            "%cKhông tìm thấy đơn hàng nào tương ứng với list_type = " +
                LIST_TYPE +
                ".",
            "font-size: 20px; color:red"
        );
        console.log(
            "%cGợi ý:%c Hãy vào trang lịch sử đơn hàng Shopee, chọn đúng tab (vd: Đã giao) rồi chạy lại.",
            "font-size: 16px;",
            "font-size: 16px; color:orange;"
        );
        console.log("================================");
        return;
    }

    tongTienTietKiem = tongtienhangchuagiam - tongtienhang;
    console.log("================================");
    console.log("%c" + PXGCert(tongtienhang), "font-size:26px;");
    console.log(
        "%c(1)Số tiền bạn ĐÃ ĐỐT vào Shopee là: " +
            "%c" +
            pxgPrice(tongtienhang) +
            " vnđ%c",
        "font-size: 20px;",
        "font-size: 26px; color:orange;font-weigth:700",
        "font-size: 20px;"
    );
    console.log("================================");
    console.log(
        "%c(2)Tổng đơn hàng đã giao: " +
            "%c" +
            pxgPrice(tongDonHang) +
            " đơn hàng",
        "font-size: 20px;",
        "font-size: 20px; color:green"
    );
    console.log(
        "%c(3)Số lượng sản phẩm đã đặt: " +
            "%c" +
            pxgPrice(tongSanPhamDaMua) +
            " sản phẩm",
        "font-size: 20px;",
        "font-size: 20px; color:#fc0000"
    );
    console.log(
        "%c(4)Tổng tiền TIẾT KIỆM được nhờ áp Mã giảm giá Shopee: " +
            "%c" +
            pxgPrice(tongTienTietKiem) +
            " vnđ",
        "font-size: 18px;",
        "font-size: 18px; color:green"
    );
    console.log(
        "%c💰TỔNG TIẾT KIỆM: " +
            "%c" +
            pxgPrice(tongTienTietKiem) +
            " vnđ",
        "font-size: 24px;",
        "font-size: 24px; color:orange;font-weigth:700"
    );
    console.log("================================");
    console.log(
        "%c👉Lấy Mã giảm giá Shopee mỗi ngày tại đây: " +
            "%chttps://magiamgiashopee.vn",
        "font-size: 24px;",
        "font-size: 24px; color:orange;font-weigth:700"
    );
    console.log(
        "%c👉Tham gia group Xóm Săn Sale: " +
            "%chttps://www.facebook.com/groups/1881099285382553",
        "font-size: 24px;",
        "font-size: 24px; color:orange;font-weigth:700"
    );
}

function PXGCert(pri) {
    if (pri <= 10000000) {
        return "HÊN QUÁ! BẠN CHƯA BỊ SHOPEE GÂY NGHIỆN 😍";
    } else if (pri > 10000000 && pri <= 50000000) {
        return "THÔI XONG! BẠN BẮT ĐẦU NGHIỆN SHOPEE RỒI 😂";
    } else if (pri > 50000000 && pri < 80000000) {
        return "ỐI GIỜI ƠI! BẠN LÀ CON NGHIỆN SHOPEE CHÍNH HIỆU 😱";
    } else {
        return "XÓA APP SHOPEE THÔI! BẠN NGHIỆN SHOPEE NẶNG QUÁ RỒI 😝";
    }
}

function pxgPrice(number, fixed) {
    if (fixed === undefined) fixed = 0;
    if (isNaN(number)) return 0;
    number = number.toFixed(fixed);
    var delimeter = ",";
    number += "";
    var rgx = /(\d+)(\d{3})/;
    while (rgx.test(number)) {
        number = number.replace(rgx, "$1" + delimeter + "$2");
    }
    return number;
}

xemBaoCaoThongKe();
