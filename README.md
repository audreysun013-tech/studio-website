<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的摄影作品集 | Photography Portfolio</title>
    <style>
        /* 基础样式 */
        body { font-family: 'Helvetica Neue', Arial, sans-serif; margin: 0; padding: 0; background-color: #111; color: #fff; }
        header { padding: 60px 20px; text-align: center; }
        h1 { font-weight: 200; letter-spacing: 5px; text-transform: uppercase; }

        /* 摄影网格 */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 15px;
            padding: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .photo-card {
            position: relative;
            overflow: hidden;
            background: #222;
            aspect-ratio: 3/2;
        }
        .photo-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
            cursor: pointer;
        }
        .photo-card:hover img { transform: scale(1.05); }

        /* 订单与价格标签 */
        .order-btn {
            position: absolute;
            bottom: 10px;
            right: 10px;
            background: rgba(255,255,255,0.9);
            color: #000;
            padding: 5px 12px;
            text-decoration: none;
            font-size: 12px;
            border-radius: 20px;
            font-weight: bold;
        }

        /* Newsletter 订阅区 */
        .newsletter-section {
            background: #1a1a1a;
            padding: 80px 20px;
            text-align: center;
            margin-top: 50px;
        }
        .newsletter-form {
            margin-top: 20px;
        }
        .newsletter-form input {
            padding: 12px;
            width: 250px;
            border: none;
            border-radius: 4px 0 0 4px;
        }
        .newsletter-form button {
            padding: 12px 24px;
            background: #fff;
            border: none;
            cursor: pointer;
            border-radius: 0 4px 4px 0;
            font-weight: bold;
        }
        
        footer { padding: 40px; text-align: center; font-size: 12px; color: #666; }
    </style>
</head>
<body>

    <header>
        <h1>LENS & MOMENT</h1>
        <p>捕捉光影的瞬间</p>
    </header>

    <div class="gallery">
        <div class="photo-card">
            <img src="https://images.unsplash.com/photo-1542038784456-1ea8e935640e?auto=format&fit=crop&w=800&q=80" alt="摄影作品">
            <a href="mailto:your@email.com?subject=订单咨询" class="order-btn">下订单 / 咨询</a>
        </div>
        <div class="photo-card">
            <img src="https://images.unsplash.com/photo-1493863641943-9b689da23b8a?auto=format&fit=crop&w=800&q=80" alt="摄影作品">
            <a href="#" class="order-btn">下订单 / 咨询</a>
        </div>
        <div class="photo-card">
            <img src="https://images.unsplash.com/photo-1469474968028-56623f02e42e?auto=format&fit=crop&w=800&q=80" alt="摄影作品">
            <a href="#" class="order-btn">下订单 / 咨询</a>
        </div>
    </div>

    <div class="newsletter-section">
        <h2>订阅我的 Newsletter</h2>
        <p>第一时间获取最新的拍摄计划和优惠信息</p>
        <form class="newsletter-form" id="sub-form">
            <input type="email" id="email-input" placeholder="输入您的电子邮箱" required>
            <button type="submit">立即订阅</button>
        </form>
        <p id="msg" style="display:none; color: #4caf50; margin-top: 10px;">感谢订阅！</p>
    </div>

    <footer>
        &copy; 2023 摄影师姓名. 保留所有权利。
    </footer>

    <script>
        // 处理订阅提交逻辑
        document.getElementById('sub-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = document.getElementById('email-input').value;
            console.log('正在收集邮箱:', email);
            
            // 这里以后可以接入 MailerLite 或其他邮件系统的 API
            document.getElementById('sub-form').style.display = 'none';
            document.getElementById('msg').style.display = 'block';
        });
    </script>
</body>
</html>
# studio-website
