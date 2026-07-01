1. Class SimpleLoader
Nhiệm vụ: Quản lý việc đọc tài liệu.

Các phương thức (Methods) cần code:

load_pdf(self, pdf_file: str): Đọc file PDF đơn lẻ bằng PyPDFLoader, đồng thời gọi hàm clean_vietnamese_text để chuẩn hóa văn bản đầu ra.

load_dir(self, dir_path: str): Quét toàn bộ thư mục bằng thư viện glob để tìm các file .pdf, lặp qua từng file để load dữ liệu và gộp chung thành một danh sách (all_docs).

2. Class TextSplitter
Nhiệm vụ: Chia nhỏ văn bản lớn thành các đoạn (chunks) vừa phải để đưa vào mô hình Embedding.

Các phương thức cần code:

__init__(self, chunk_size: int = 400, chunk_overlap: int = 120): Khởi tạo bộ chia RecursiveCharacterTextSplitter với các tham số cấu hình và danh sách ký tự phân tách (separators = ["\n\n", "\n", " ", ""]).

split(self, documents): Thực thi việc cắt nhỏ các tài liệu được truyền vào.

3. Class VectorDB
Nhiệm vụ: Lưu trữ và truy vấn vector đặc trưng (Embeddings) của văn bản.

Các phương thức cần code:

__init__(self, documents=None, embedding_model: str = "...", collection_name: str = "...", persist_dir: str = "..."): Cấu hình mô hình nhúng HuggingFaceEmbeddings và khởi tạo database.

_build_db(self, documents): Phương thức nội bộ (private) để kiểm tra xem dữ liệu đã tồn tại trong database chưa. Nếu chưa (hoặc có tài liệu mới truyền vào), tiến hành tạo database từ danh sách documents thông qua Chroma.from_documents.

get_retriever(self, search_kwargs: dict = None): Trả về một đối tượng retriever (self.db.as_retriever) với cơ chế tìm kiếm độ tương đồng (search_type="similarity") để phục vụ việc tra cứu ngữ cảnh.

4. Class FocusedAnswerParser (Kế thừa từ StrOutputParser)
Nhiệm vụ: Hậu xử lý văn bản (Post-processing) câu trả lời từ LLM trước khi hiển thị lên giao diện UI.

Các phương thức cần code:

parse(self, text: str) -> str: Cắt bỏ phần text dư thừa không cần thiết, lọc bỏ các ký tự dạng danh sách (•, -, *), chỉ giữ lại khoảng 5 câu hoàn chỉnh đầu tiên của câu trả lời.

5. Class OfflineRAG
Nhiệm vụ: Gắn kết các thành phần (Retriever -> Prompt -> LLM -> Parser) thành một chuỗi (Chain) hoàn chỉnh.

Các phương thức cần code:

__init__(self, llm): Tiếp nhận mô hình ngôn ngữ lớn (LLM) và cấu hình cấu trúc PromptTemplate bằng tiếng Việt phục vụ cho tác vụ QA tài liệu.

get_chain(self, retriever): Định nghĩa hàm phụ format_docs để làm sạch/gộp các đoạn tài liệu tìm được, sau đó sử dụng cú pháp LCEL (|) để nối mạch xử lý và trả về một rag_chain.

Điểm yếu chí mạng: Class FocusedAnswerParser đang dùng hardcode định dạng [TRẢ LỜI]: và cắt chuỗi dựa trên dấu chấm câu (. ). Nếu mô hình LLM (Qwen2.5-3B-Instruct) tùy biến câu trả lời lệch khỏi khuôn mẫu này hoặc không dùng dấu chấm để ngắt câu đúng chuẩn, toàn bộ chuỗi kết quả trả về UI sẽ bị rỗng hoặc lỗi cắt chữ nghiêm trọng.