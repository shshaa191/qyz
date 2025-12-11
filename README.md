<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>动态图片展示</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f2f5;
            overflow-x: hidden;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
            text-align: center;
        }
        .start-button {
            display: inline-block;
            padding: 15px 30px;
            font-size: 18px;
            font-weight: 600;
            color: white;
            background-color: #007bff;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
        }
        .start-button:hover {
            background-color: #0056b3;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        .image-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
        }
        .floating-image {
            position: absolute;
            max-width: 150px;
            max-height: 150px;
            opacity: 0;
            animation: fadeInOut 2s ease-in-out forwards;
        }
        @keyframes fadeInOut {
            0% {
                opacity: 0;
                transform: scale(0.5);
            }
            10% {
                opacity: 1;
                transform: scale(1);
            }
            90% {
                opacity: 1;
                transform: scale(1);
            }
            100% {
                opacity: 0;
                transform: scale(0.5);
            }
        }
        .back-button {
            position: fixed;
            top: 20px;
            left: 20px;
            padding: 10px 20px;
            background-color: #6c757d;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            text-decoration: none;
            z-index: 1001;
        }
        .back-button:hover {
            background-color: #5a6268;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1 class="text-4xl font-bold mb-8 text-gray-800">动态图片展示</h1>
        <p class="text-xl text-gray-600 mb-12">点击下方按钮开始展示动态图片</p >
        <a href=" " class="start-button" id="startButton">开始展示</a >
    </div>

    <div class="image-container" id="imageContainer"></div>

    <script>
        // 图片 URL
        const imageUrl = "https://p3-flow-imagex-download-sign.byteimg.com/tos-cn-i-a9rns2rl98/7b06800191b147eeb0cbb0a4f73bda17.jpg~tplv-a9rns2rl98-24:720:720.image?rcl=2025121120323350BDE89601CFB37F3BD0&rk3s=8e244e95&rrcfp=8a172a1a&x-expires=1766061154&x-signature=zZg2pOoqF5W5tdLMVjbAT1O2O3E%3D";
        
        // 图片数量和间隔
        const imageCount = 200;
        const interval = 100; // 0.1秒
        
        // 获取容器
        const imageContainer = document.getElementById("imageContainer");
        const startButton = document.getElementById("startButton");
        
        // 开始展示图片
        startButton.addEventListener("click", function(event) {
            event.preventDefault();
            
            // 隐藏按钮和文字
            document.querySelector(".container").style.display = "none";
            
            // 创建返回按钮
            const backButton = document.createElement("a");
            backButton.href = "index.html";
            backButton.className = "back-button";
            backButton.textContent = "返回首页";
            document.body.appendChild(backButton);
            
            // 生成图片
            let count = 0;
            const timer = setInterval(() => {
                if (count >= imageCount) {
                    clearInterval(timer);
                    return;
                }
                
                createFloatingImage();
                count++;
            }, interval);
        });
        
        // 创建浮动图片
        function createFloatingImage() {
            const img = document.createElement("img");
            img.src = imageUrl;
            img.className = "floating-image";
            
            // 随机位置
            const x = Math.random() * (window.innerWidth - 150);
            const y = Math.random() * (window.innerHeight - 150);
            
            // 随机大小
            const size = 50 + Math.random() * 100;
            
            // 应用样式
            img.style.left = `${x}px`;
            img.style.top = `${y}px`;
            img.style.width = `${size}px`;
            img.style.height = "auto";
            
            // 添加到容器
            imageContainer.appendChild(img);
            
            // 2秒后移除图片
            setTimeout(() => {
                if (img.parentNode === imageContainer) {
                    imageContainer.removeChild(img);
                }
            }, 2000);
        }
    </script>
</body>
</html>
几把一个
