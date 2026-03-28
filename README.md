# Image Uploader

เว็บอัพโหลดรูปภาพไปยัง Vercel Blob พร้อมรับ URL และ Image Tag

## Features

- ลาก & วางไฟล์หรือคลิกเลือก
- อัพโหลดได้สูงสุด 100 รูปต่อครั้ง
- Preview รูปก่อนอัพโหลด
- แสดง URL และ `<img>` tag พร้อม copy
- รองรับไฟล์ภาพทุกประเภท (สูงสุด 4.5MB ต่อไฟล์)

## Tech Stack

- Next.js 14 (App Router)
- Vercel Blob Storage
- Tailwind CSS
- TypeScript

## Getting Started

### 1. Clone & Install

```bash
git clone <repo-url>
cd image-uploader
npm install
```

### 2. Setup Environment

สร้างไฟล์ `.env.local` และเพิ่ม token:

```env
BLOB_READ_WRITE_TOKEN=vercel_blob_rw_xxxxx
```

รับ token ได้จาก:
1. ไปที่ [Vercel Dashboard](https://vercel.com)
2. เลือก Project > Storage > Create Database > Blob
3. Copy `BLOB_READ_WRITE_TOKEN`

### 3. Run Development Server

```bash
npm run dev
```

เปิด [http://localhost:3000](http://localhost:3000)

## Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/image-uploader)

1. Push โค้ดไป GitHub
2. Import project ใน Vercel
3. เพิ่ม Environment Variable `BLOB_READ_WRITE_TOKEN`
4. Deploy!

## License

MIT

