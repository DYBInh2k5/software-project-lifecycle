# Vai trò: Frontend Developer

## Tổng quan
Frontend Developer xây dựng **giao diện người dùng**: những gì người dùng nhìn thấy và tương tác. Frontend kết nối API từ Backend để hiển thị dữ liệu và gửi hành động của người dùng lên server.

---

## Công việc hàng ngày

### Nhận task mới
```
1. Xem Figma design chi tiết (đọc từng pixel, màu sắc, spacing)
2. Đọc tài liệu BA để hiểu business logic
3. Xem API spec (Swagger) để biết dữ liệu nhận về
4. Hỏi BA/Designer nếu có điểm chưa rõ về UI/UX
5. Hỏi Backend nếu API chưa có hoặc response không đúng
```

### Phát triển một màn hình

**Quy trình:**
```
1. Tạo nhánh Git
   git checkout -b feature/POS-124-product-list-page

2. Phân tích components cần tạo
   ProductListPage
   ├── ProductFilter (search, category filter)
   ├── ProductTable (danh sách)
   │   └── ProductRow (mỗi dòng)
   ├── Pagination
   └── ProductActions (thêm mới, xuất Excel)

3. Xây dựng từng component
4. Kết nối API
5. Xử lý loading, error, empty states
6. Responsive design
7. Test trên các trình duyệt
8. Self-review với Figma
9. Tạo Pull Request
```

---

### Viết Component chuẩn (React ví dụ)

```jsx
// ProductListPage.tsx
const ProductListPage = () => {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const [filters, setFilters] = useState({ search: '', categoryId: '', page: 1 });
  const [total, setTotal] = useState(0);

  useEffect(() => {
    fetchProducts();
  }, [filters]);

  const fetchProducts = async () => {
    setLoading(true);
    setError(null);
    try {
      const res = await productApi.getList(filters);
      setProducts(res.data.items);
      setTotal(res.data.total);
    } catch (err) {
      setError('Không thể tải danh sách sản phẩm. Vui lòng thử lại.');
    } finally {
      setLoading(false);
    }
  };

  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage message={error} onRetry={fetchProducts} />;
  if (products.length === 0) return <EmptyState message="Chưa có sản phẩm nào" />;

  return (
    <div>
      <ProductFilter onFilterChange={setFilters} />
      <ProductTable products={products} onDelete={handleDelete} />
      <Pagination total={total} page={filters.page} onChange={handlePageChange} />
    </div>
  );
};
```

**Luôn xử lý 3 trạng thái:**
```
1. Loading state: Hiển thị spinner / skeleton
2. Error state: Thông báo lỗi + nút retry
3. Empty state: Thông báo "Chưa có dữ liệu"
```

---

### Validate form

```jsx
// Validate trước khi gửi API
const validateProductForm = (values) => {
  const errors = {};
  
  if (!values.name?.trim()) {
    errors.name = 'Tên sản phẩm không được để trống';
  } else if (values.name.length > 255) {
    errors.name = 'Tên sản phẩm tối đa 255 ký tự';
  }
  
  if (!values.price || isNaN(values.price)) {
    errors.price = 'Giá bán phải là số';
  } else if (values.price < 0) {
    errors.price = 'Giá bán không được âm';
  }
  
  if (!values.categoryId) {
    errors.categoryId = 'Vui lòng chọn danh mục';
  }
  
  return errors;
};
```

---

### Quản lý state

**Nguyên tắc:**
```
Local state (useState): Data chỉ dùng trong 1 component
Shared state (Context / Zustand / Redux): Data dùng nhiều component
Server state (React Query / SWR): Data từ API, có cache tự động

Ví dụ:
  - Dữ liệu user đang đăng nhập → Context / Zustand
  - Danh sách sản phẩm → React Query (tự cache, refetch)
  - Form input → useState
  - Giỏ hàng POS → Zustand (persist localStorage)
```

---

### Xử lý Authentication

```javascript
// Interceptor tự động thêm token và xử lý 401
axiosInstance.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

axiosInstance.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Token hết hạn → thử refresh
      try {
        const newToken = await refreshAccessToken();
        error.config.headers.Authorization = `Bearer ${newToken}`;
        return axiosInstance(error.config); // Retry request
      } catch {
        // Refresh cũng lỗi → đăng xuất
        logout();
        navigate('/login');
      }
    }
    return Promise.reject(error);
  }
);
```

---

### Phân quyền trên UI

```jsx
// Ẩn/hiện nút theo permission
const { hasPermission } = useAuth();

return (
  <div>
    <ProductTable products={products} />
    
    {hasPermission('product.create') && (
      <Button onClick={openCreateModal}>Thêm sản phẩm</Button>
    )}
    
    {hasPermission('product.delete') && (
      <Button variant="danger" onClick={handleDelete}>Xóa</Button>
    )}
  </div>
);
```

---

### Responsive Design

```css
/* Mobile-first approach */
.product-grid {
  display: grid;
  grid-template-columns: 1fr;  /* Mobile: 1 cột */
}

@media (min-width: 768px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);  /* Tablet: 2 cột */
  }
}

@media (min-width: 1200px) {
  .product-grid {
    grid-template-columns: repeat(4, 1fr);  /* Desktop: 4 cột */
  }
}
```

---

### Performance Frontend

```javascript
// Lazy loading component (chỉ load khi cần)
const ReportPage = lazy(() => import('./pages/ReportPage'));

// Debounce search (tránh gọi API mỗi phím gõ)
const debouncedSearch = useDebounce(searchText, 300);
useEffect(() => {
  if (debouncedSearch) fetchProducts(debouncedSearch);
}, [debouncedSearch]);

// Virtualization cho danh sách dài (chỉ render rows đang hiển thị)
import { FixedSizeList } from 'react-window';
<FixedSizeList height={600} itemCount={10000} itemSize={50}>
  {Row}
</FixedSizeList>

// Memo để tránh re-render không cần thiết
const ProductRow = React.memo(({ product }) => ...)
```

---

## Checklist trước khi tạo PR

```
UI/UX:
□ Giống Figma design không (pixel-perfect khi cần)
□ Responsive trên mobile, tablet, desktop
□ Font, màu sắc đúng design system

Functionality:
□ Loading state hiển thị đúng
□ Error state có thông báo rõ ràng
□ Empty state có hiển thị
□ Form validation đúng
□ Dữ liệu hiển thị đúng

Code:
□ Không có console.log còn sót
□ Không có hardcode string (dùng constants)
□ Không có dead code
□ Component có tên rõ ràng

Browser:
□ Test trên Chrome
□ Test trên Firefox (nếu yêu cầu)
□ Test trên Edge
```

---

## Những lỗi thường gặp

```
✗ Chỉ handle happy path, không handle error/loading/empty
✗ Gọi API mỗi lần keystroke (không debounce)
✗ Không xử lý race condition khi gọi API nhiều lần
✗ Hardcode text/màu/spacing thay vì dùng design system
✗ Không lazy load route → bundle quá lớn
✗ Lưu sensitive data (password, token) vào localStorage không mã hóa
✗ Render toàn bộ danh sách 10,000 items một lúc
✗ Quên cleanup useEffect (memory leak)
```

---

## Công cụ thường dùng

| Công cụ | Mục đích |
|---------|----------|
| VS Code | IDE |
| Figma | Xem design |
| Chrome DevTools | Debug, inspect, performance |
| React DevTools | Debug React component |
| Storybook | Xây dựng component library |
| Git | Version control |
| Webpack Bundle Analyzer | Phân tích bundle size |
