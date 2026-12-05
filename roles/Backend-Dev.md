# Vai trò: Backend Developer

## Tổng quan
Backend Developer xây dựng **phần xử lý phía máy chủ**: API, business logic, database, tích hợp hệ thống bên ngoài. Người dùng không nhìn thấy phần này nhưng mọi thứ đều phụ thuộc vào nó.

---

## Công việc hàng ngày

### Nhận task mới
```
1. Đọc kỹ task description trên Jira
2. Xem UI design trên Figma (để hiểu dữ liệu cần trả về)
3. Đọc tài liệu BA về business rules
4. Hỏi ngay nếu có điểm chưa rõ (TRƯỚC khi code)
5. Ước lượng lại nếu task phức tạp hơn ban đầu → báo PM
```

### Phát triển một API endpoint

**Quy trình chuẩn:**
```
1. Tạo nhánh Git từ develop
   git checkout -b feature/POS-123-create-product

2. Viết database migration (nếu cần schema mới)
   -- V1.1__add_products_table.sql
   CREATE TABLE products (...)

3. Tạo/cập nhật Model/Entity

4. Viết Repository (tương tác DB)
   - Hàm findById, findAll, create, update, delete
   - Dùng parameterized queries (tránh SQL injection)

5. Viết Service (business logic)
   - Validate business rules
   - Xử lý logic nghiệp vụ
   - Gọi repository

6. Viết Controller (nhận request, trả response)
   - Validate input (kiểu dữ liệu, required fields)
   - Gọi service
   - Format response

7. Viết Unit Test cho service
   - Happy path
   - Error cases
   - Business rule cases

8. Test thủ công bằng Postman

9. Tạo Pull Request
```

**Ví dụ API tạo sản phẩm (Node.js / Express):**

```javascript
// Controller
async createProduct(req, res) {
  try {
    const { name, sku, price, categoryId } = req.body;
    const product = await productService.create({ name, sku, price, categoryId });
    return res.status(201).json({
      success: true,
      data: product,
      message: 'Tạo sản phẩm thành công'
    });
  } catch (error) {
    if (error.code === 'PRODUCT_DUPLICATE_SKU') {
      return res.status(409).json({ success: false, error });
    }
    throw error; // Để global error handler xử lý
  }
}

// Service
async create({ name, sku, price, categoryId }) {
  // Validate business rule
  const existing = await productRepo.findBySku(sku);
  if (existing) {
    throw new AppError('PRODUCT_DUPLICATE_SKU', 'Mã SKU đã tồn tại');
  }
  
  const category = await categoryRepo.findById(categoryId);
  if (!category) {
    throw new AppError('CATEGORY_NOT_FOUND', 'Danh mục không tồn tại');
  }

  return productRepo.create({ name, sku, price, categoryId });
}
```

---

### Viết Unit Test

```javascript
describe('ProductService.create', () => {
  it('should create product successfully', async () => {
    // Arrange
    mockProductRepo.findBySku.mockResolvedValue(null);
    mockCategoryRepo.findById.mockResolvedValue({ id: 'cat-1' });
    mockProductRepo.create.mockResolvedValue({ id: 'prod-1', name: 'Test' });
    
    // Act
    const result = await productService.create({
      name: 'Test Product',
      sku: 'SKU-001',
      price: 100000,
      categoryId: 'cat-1'
    });
    
    // Assert
    expect(result.id).toBe('prod-1');
    expect(mockProductRepo.create).toHaveBeenCalledOnce();
  });

  it('should throw error when SKU already exists', async () => {
    mockProductRepo.findBySku.mockResolvedValue({ id: 'existing' });
    
    await expect(
      productService.create({ name: 'X', sku: 'SKU-001', price: 100000, categoryId: 'cat-1' })
    ).rejects.toThrow('PRODUCT_DUPLICATE_SKU');
  });
});
```

---

### Viết Database Migration

**Nguyên tắc:**
```
✓ Migration phải có up và down (rollback được)
✓ Không sửa migration đã chạy (tạo migration mới)
✓ Đặt tên rõ ràng: V1.2__add_discount_to_orders.sql
✓ Test migration trên môi trường develop trước
✓ Không dùng ALTER TABLE xóa cột trực tiếp trên Production

Ví dụ:
-- up
ALTER TABLE orders ADD COLUMN discount DECIMAL(15,2) DEFAULT 0;

-- down
ALTER TABLE orders DROP COLUMN discount;
```

---

### Tích hợp API bên ngoài

**Ví dụ tích hợp MISA phát hành hóa đơn điện tử:**

```javascript
class MisaService {
  async issueInvoice(orderData) {
    const payload = this.mapOrderToMisaFormat(orderData);
    
    try {
      const response = await this.httpClient.post('/invoice/create', payload, {
        timeout: 10000,
        headers: { Authorization: `Bearer ${this.apiKey}` }
      });
      
      return { success: true, invoiceCode: response.data.invoiceCode };
      
    } catch (error) {
      if (error.response?.status === 400) {
        // MISA trả về lỗi validation
        throw new AppError('INVOICE_VALIDATION_ERROR', error.response.data.message);
      }
      // Lỗi kết nối hoặc timeout → log và xử lý sau
      await this.logFailedInvoice(orderData.id, error);
      throw new AppError('INVOICE_SERVICE_UNAVAILABLE', 'Dịch vụ hóa đơn tạm thời không khả dụng');
    }
  }
  
  mapOrderToMisaFormat(order) {
    return {
      sellerTaxCode: process.env.COMPANY_TAX_CODE,
      buyerName: order.customerName,
      items: order.items.map(item => ({
        name: item.productName,
        quantity: item.quantity,
        unitPrice: item.price,
        taxRate: 0.1  // 10% VAT
      }))
    };
  }
}
```

---

### Xử lý Transactions

```javascript
// Khi tạo đơn hàng: phải vừa tạo order, trừ kho, ghi payment
async createOrder(orderData) {
  const trx = await db.transaction();
  try {
    const order = await orderRepo.create(orderData, trx);
    
    for (const item of orderData.items) {
      await inventoryRepo.decreaseStock(item.productId, item.quantity, trx);
    }
    
    await paymentRepo.create({
      orderId: order.id,
      amount: order.total,
      method: orderData.paymentMethod
    }, trx);
    
    await trx.commit();
    return order;
    
  } catch (error) {
    await trx.rollback();
    throw error;
  }
}
```

---

## Những lỗi thường gặp Backend Dev cần tránh

```
✗ Không validate input (SQL injection, XSS risk)
✗ Hardcode secret key trong code
✗ Không dùng transaction khi cần atomic operation
✗ N+1 query (query DB trong vòng lặp)
✗ Trả về lỗi 500 không có message rõ ràng
✗ Không handle timeout khi gọi API bên ngoài
✗ Không log đủ thông tin khi có lỗi
✗ Trả về dữ liệu nhạy cảm trong response (password hash, internal ids...)
```

---

## Công cụ thường dùng

| Công cụ | Mục đích |
|---------|----------|
| VS Code / IntelliJ | IDE |
| Git + GitLab | Version control |
| Postman | Test API |
| Docker | Local DB, services |
| DBeaver / TablePlus | Query database |
| Swagger UI | Test và doc API |
| Datadog / Sentry | Monitor và track lỗi |
| Redis CLI | Debug cache |
