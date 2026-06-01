# aes-image-encryption
A Python GUI application for encrypting and decrypting images using the advanced AES algorithm.
# ==========================================
# المطور: يحيى مجاهد صالح شالف
# Developer: Yahya Mujahed Saleh Shalef
# المشروع: تطبيق تشفير الصور باستخدام AES
# ==========================================

import tkinter as tk
from tkinter import filedialog, messagebox
from PIL import Image, ImageTk
import numpy as np
from Crypto.Cipher import AES

# دوال للحشو وإزالة الحشو (PKCS7)
def pad(data):
    pad_length = 16 - (len(data) % 16)
    return data + bytes([pad_length] * pad_length)

def unpad(data):
    pad_length = data[-1]
    return data[:-pad_length]

# المتغيرات العالمية لتخزين بيانات الصورة
original_image = None
original_array = None

def load_image():
    global original_image, original_array, original_photo
    file_path = filedialog.askopenfilename(filetypes=[("Image Files", "*.png;*.jpg;*.jpeg;*.bmp")])
    if file_path:
        # فتح الصورة وتحويلها إلى صيغة RGB
        original_image = Image.open(file_path).convert('RGB')
        original_array = np.array(original_image)
        original_photo = ImageTk.PhotoImage(original_image)
        label_original.config(image=original_photo)
        label_original.image = original_photo
        # تفريغ صورة النتيجة
        label_result.config(image='')
        label_result.image = None

def aes_encrypt():
    global original_array
    if original_array is None:
        messagebox.showerror("خطأ", "يرجى تحميل صورة أولاً")
        return

    key_input = key_entry.get()
    if not key_input:
        messagebox.showerror("خطأ", "يرجى إدخال مفتاح التشفير")
        return

    # التأكد من أن المفتاح بطول 16 بايت (إذا كان أقل يتم ملؤه برمز '0')
    key = key_input.encode('utf-8')
    if len(key) < 16:
        key = key.ljust(16, b'0')
    else:
        key = key[:16]

    cipher = AES.new(key, AES.MODE_ECB)

    # تحويل بيانات الصورة إلى بايتات
    flat = original_array.flatten()
    data = bytes(flat)
    padded_data = pad(data)

    # تشفير البيانات
    encrypted_data = cipher.encrypt(padded_data)
    # استخدام عدد البايتات الأصلي لإعادة تشكيل الصورة
    num_bytes = original_array.size
    encrypted_data = encrypted_data[:num_bytes]

    # تحويل البيانات المشفرة إلى مصفوفة بنفس شكل الصورة الأصلية
    encrypted_array = np.frombuffer(encrypted_data, dtype=np.uint8).reshape(original_array.shape)
    encrypted_image = Image.fromarray(encrypted_array)
    encrypted_photo = ImageTk.PhotoImage(encrypted_image)
    label_result.config(image=encrypted_photo)
    label_result.image = encrypted_photo

def aes_decrypt():
    global original_array
    if original_array is None:
        messagebox.showerror("خطأ", "يرجى تحميل صورة أولاً")
        return

    key_input = key_entry.get()
    if not key_input:
        messagebox.showerror("خطأ", "يرجى إدخال مفتاح التشفير")
        return

    key = key_input.encode('utf-8')
    if len(key) < 16:
        key = key.ljust(16, b'0')
    else:
        key = key[:16]

    cipher = AES.new(key, AES.MODE_ECB)

    # نعيد تشفير البيانات كاملة (مع الحشو) للحصول على النسخة المشفرة الكاملة
    flat = original_array.flatten()
    data = bytes(flat)
    padded_data = pad(data)
    encrypted_full = cipher.encrypt(padded_data)
    # فك التشفير
    decrypted_padded = cipher.decrypt(encrypted_full)
    decrypted_data = unpad(decrypted_padded)

    # إعادة تشكيل الصورة من البيانات المفكوكة
    decrypted_array = np.frombuffer(decrypted_data, dtype=np.uint8).reshape(original_array.shape)
    decrypted_image = Image.fromarray(decrypted_array)
    decrypted_photo = ImageTk.PhotoImage(decrypted_image)
    label_result.config(image=decrypted_photo)
    label_result.image = decrypted_photo

# إنشاء الواجهة الرئيسية باستخدام tkinter
root = tk.Tk()
root.title("تطبيق تشفير AES للصور")
root.geometry("800x600")

btn_load = tk.Button(root, text="تحميل الصورة", command=load_image)
btn_load.pack(pady=10)

tk.Label(root, text="مفتاح التشفير (16 حرف على الأقل):").pack(pady=5)
key_entry = tk.Entry(root, width=30)
key_entry.pack(pady=5)

btn_encrypt = tk.Button(root, text="تشفير الصورة باستخدام AES", command=aes_encrypt)
btn_encrypt.pack(pady=5)

btn_decrypt = tk.Button(root, text="فك تشفير الصورة", command=aes_decrypt)
btn_decrypt.pack(pady=5)

frame = tk.Frame(root)
frame.pack(pady=10)

# عرض الصورة الأصلية
label_original = tk.Label(frame, text="الصورة الأصلية")
label_original.pack(side="left", padx=10)

# عرض الصورة بعد التشفير/فك التشفير
label_result = tk.Label(frame, text="النتيجة")
label_result.pack(side="right", padx=10)

root.mainloop()
