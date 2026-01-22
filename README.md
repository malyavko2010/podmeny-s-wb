<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Подмены с WB</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), 
                        url('https://avatars.mds.yandex.net/i?id=67edafd7359b164240f45b05121cf4a4bdb7c459-12572791-images-thumbs&n=13');
            background-size: cover;
            background-attachment: fixed;
            background-position: center;
            color: #f0f0f0;
            min-height: 100vh;
            padding-bottom: 50px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            text-align: center;
            padding: 40px 0 30px;
            animation: fadeIn 1.5s ease-out;
        }

        h1 {
            font-size: 3.5rem;
            color: #ffcc00;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8);
            margin-bottom: 10px;
            letter-spacing: 1.5px;
        }

        .subtitle {
            font-size: 1.2rem;
            color: #ddd;
            max-width: 800px;
            margin: 0 auto 30px;
        }

        .info-section {
            background-color: rgba(30, 30, 40, 0.85);
            border-radius: 15px;
            padding: 25px;
            margin: 0 auto 40px;
            max-width: 900px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
            animation: slideUp 1.2s ease-out;
            border-left: 5px solid #ff9900;
        }

        .info-section h2 {
            color: #ffcc00;
            margin-bottom: 15px;
            font-size: 1.8rem;
        }

        .info-section p {
            line-height: 1.6;
            font-size: 1.1rem;
        }

        .discount-badge {
            display: inline-block;
            background: linear-gradient(45deg, #ff3300, #ff9900);
            color: white;
            padding: 8px 20px;
            border-radius: 30px;
            font-weight: bold;
            margin-top: 15px;
            animation: pulse 2s infinite;
        }

        .tabs-container {
            background-color: rgba(40, 40, 50, 0.9);
            border-radius: 15px;
            overflow: hidden;
            margin-bottom: 40px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
            animation: fadeIn 2s ease-out;
        }

        .main-tabs {
            display: flex;
            background-color: rgba(20, 20, 30, 0.95);
            overflow-x: auto;
        }

        .main-tab {
            flex: 1;
            padding: 20px 10px;
            text-align: center;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.4s ease;
            color: #ccc;
            border-bottom: 3px solid transparent;
            min-width: 150px;
        }

        .main-tab:hover {
            background-color: rgba(50, 50, 70, 0.9);
            color: #ffcc00;
        }

        .main-tab.active {
            background-color: rgba(60, 60, 80, 0.95);
            color: #ffcc00;
            border-bottom: 3px solid #ff9900;
        }

        .sub-tabs {
            display: flex;
            background-color: rgba(30, 30, 45, 0.9);
            padding: 0 20px;
            overflow-x: auto;
        }

        .sub-tab {
            padding: 15px 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            color: #ddd;
            font-weight: 500;
            white-space: nowrap;
            border-bottom: 2px solid transparent;
        }

        .sub-tab:hover {
            color: #ff9900;
            background-color: rgba(50, 50, 70, 0.5);
        }

        .sub-tab.active {
            color: #ffcc00;
            border-bottom: 2px solid #ffcc00;
            background-color: rgba(60, 60, 80, 0.5);
        }

        .content-area {
            padding: 30px;
            min-height: 500px;
            animation: fadeInContent 0.8s ease-out;
        }

        .category-title {
            color: #ffcc00;
            font-size: 2.2rem;
            margin-bottom: 25px;
            text-align: center;
            text-shadow: 1px 1px 4px rgba(0, 0, 0, 0.7);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
        }

        .product-card {
            background-color: rgba(50, 50, 65, 0.85);
            border-radius: 12px;
            overflow: hidden;
            transition: all 0.4s ease;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.4);
            border: 1px solid rgba(255, 204, 0, 0.2);
            display: flex;
            flex-direction: column;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.6);
            border-color: rgba(255, 204, 0, 0.5);
        }

        .product-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            background-color: rgba(70, 70, 90, 0.7);
        }

        .product-info {
            padding: 20px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .product-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 10px;
            color: #fff;
            min-height: 60px;
            flex-grow: 1;
        }

        .product-article {
            font-size: 0.85rem;
            color: #aaa;
            margin-bottom: 15px;
            font-family: monospace;
            background-color: rgba(0, 0, 0, 0.2);
            padding: 5px 10px;
            border-radius: 5px;
            display: inline-block;
        }

        .product-price {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin: 15px 0;
        }

        .old-price {
            text-decoration: line-through;
            color: #aaa;
            font-size: 0.9rem;
        }

        .new-price {
            color: #ff9900;
            font-size: 1.5rem;
            font-weight: 700;
        }

        .discount-tag {
            background-color: #ff3300;
            color: white;
            padding: 5px 10px;
            border-radius: 5px;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .product-actions {
            display: flex;
            justify-content: space-between;
            margin-top: auto;
        }

        .wb-link {
            background-color: #a50034;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            text-decoration: none;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-grow: 1;
            margin-right: 10px;
        }

        .wb-link:hover {
            background-color: #c9003f;
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(165, 0, 52, 0.4);
        }

        .details-btn {
            background-color: rgba(255, 204, 0, 0.9);
            color: #333;
            border: none;
            padding: 10px 15px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .details-btn:hover {
            background-color: #ffcc00;
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(255, 204, 0, 0.4);
        }

        .empty-category {
            text-align: center;
            padding: 60px 20px;
            color: #aaa;
            font-size: 1.3rem;
            grid-column: 1 / -1;
        }

        .empty-category i {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #666;
        }

        .external-data-info {
            background-color: rgba(0, 100, 200, 0.2);
            border-radius: 10px;
            padding: 15px;
            margin-top: 20px;
            text-align: center;
            border: 1px solid rgba(100, 150, 255, 0.3);
        }

        .external-data-info a {
            color: #4da6ff;
            text-decoration: none;
            font-weight: 600;
        }

        .external-data-info a:hover {
            text-decoration: underline;
        }

        footer {
            text-align: center;
            padding: 30px 0;
            color: #aaa;
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            margin-top: 40px;
        }

        .loading {
            text-align: center;
            padding: 50px;
            font-size: 1.2rem;
            color: #ffcc00;
        }

        /* Анимации */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes slideUp {
            from { 
                opacity: 0;
                transform: translateY(30px);
            }
            to { 
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInContent {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        /* Адаптивность */
        @media (max-width: 768px) {
            h1 {
                font-size: 2.5rem;
            }
            
            .main-tab {
                min-width: 120px;
                padding: 15px 5px;
                font-size: 1rem;
            }
            
            .sub-tab {
                padding: 12px 15px;
                font-size: 0.9rem;
            }
            
            .content-area {
                padding: 20px;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
            
            .product-actions {
                flex-direction: column;
            }
            
            .wb-link {
                margin-right: 0;
                margin-bottom: 10px;
            }
        }

        @media (max-width: 480px) {
            h1 {
                font-size: 2rem;
            }
            
            .main-tabs {
                flex-direction: column;
            }
            
            .sub-tabs {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .products-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-tags"></i> Подмены с WB</h1>
            <p class="subtitle">Новые вещи, возвращённые на пункты выдачи, с большой скидкой</p>
        </header>
        
        <section class="info-section">
            <h2><i class="fas fa-info-circle"></i> Общая информация</h2>
            <p>На данном сайте представлены новые вещи, которые были возвращены на ПВЗ по несоответствию со штрихкодом. Для реализации оформлена скидка 40% на каждый товар.</p>
            <div class="discount-badge">
                <i class="fas fa-percentage"></i> СКИДКА 40% НА КАЖДЫЙ ТОВАР
            </div>
        </section>
        
        <div class="tabs-container">
            <div class="main-tabs">
                <div class="main-tab active" data-tab="women">
                    <i class="fas fa-female"></i> Для женщин
                </div>
                <div class="main-tab" data-tab="men">
                    <i class="fas fa-male"></i> Для мужчин
                </div>
                <div class="main-tab" data-tab="children">
                    <i class="fas fa-child"></i> Для детей
                </div>
                <div class="main-tab" data-tab="other">
                    <i class="fas fa-ellipsis-h"></i> Прочее
                </div>
            </div>
            
            <div class="sub-tabs">
                <!-- Подвкладки для женщин -->
                <div class="sub-tab active" data-subtab="women-clothing" data-parent="women">
                    <i class="fas fa-tshirt"></i> Одежда
                </div>
                <div class="sub-tab" data-subtab="women-shoes" data-parent="women">
                    <i class="fas fa-shoe-prints"></i> Обувь
                </div>
                <div class="sub-tab" data-subtab="women-lingerie" data-parent="women">
                    <i class="fas fa-vest"></i> Нижнее белье
                </div>
                
                <!-- Подвкладки для мужчин (скрыты по умолчанию) -->
                <div class="sub-tab" data-subtab="men-clothing" data-parent="men" style="display: none;">
                    <i class="fas fa-tshirt"></i> Одежда
                </div>
                <div class="sub-tab" data-subtab="men-shoes" data-parent="men" style="display: none;">
                    <i class="fas fa-shoe-prints"></i> Обувь
                </div>
                <div class="sub-tab" data-subtab="men-lingerie" data-parent="men" style="display: none;">
                    <i class="fas fa-vest"></i> Нижнее белье
                </div>
                
                <!-- Подвкладки для детей (скрыты по умолчанию) -->
                <div class="sub-tab" data-subtab="children-clothing" data-parent="children" style="display: none;">
                    <i class="fas fa-tshirt"></i> Одежда
                </div>
                <div class="sub-tab" data-subtab="children-shoes" data-parent="children" style="display: none;">
                    <i class="fas fa-shoe-prints"></i> Обувь
                </div>
                <div class="sub-tab" data-subtab="children-toys" data-parent="children" style="display: none;">
                    <i class="fas fa-gamepad"></i> Игрушки
                </div>
                
                <!-- Подвкладки для прочего (скрыты по умолчанию) -->
                <div class="sub-tab" data-subtab="other-misc" data-parent="other" style="display: none;">
                    <i class="fas fa-box-open"></i> Разное
                </div>
            </div>
            
            <div class="content-area">
                <h2 class="category-title">Для женщин - Одежда</h2>
                
                <div class="external-data-info">
                    <p><i class="fas fa-external-link-alt"></i> Данные товаров загружаются из внешнего источника:</p>
                    <p><a href="https://disk.yandex.ru/edit/d/t0XUJXVOxyUQwdytDR-mZiPegnqahzm72s0qoIz-cKg6M1k4MWNZWkxoZw" target="_blank">
                        https://disk.yandex.ru/edit/d/t0XUJXVOxyUQwdytDR-mZiPegnqahzm72s0qoIz-cKg6M1k4MWNZWkxoZw
                    </a></p>
                </div>
                
                <div class="products-grid" id="products-container">
                    <!-- Товары будут загружены сюда -->
                    <div class="loading">
                        <i class="fas fa-spinner fa-spin"></i> Загрузка товаров...
                    </div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>© 2023 Подмены с WB. Все права защищены.</p>
            <p>Все товары новые, с бирками, возвращены на ПВЗ по несоответствию со штрихкодом.</p>
            <p>Ссылки ведут на официальный сайт Wildberries для проверки артикулов.</p>
        </footer>
    </div>

    <script>
        // Данные о товарах с артикулами и ссылками на WB
        const productsData = {
            // Товары для женщин - Одежда
            'women-clothing': [
                { 
                    id: 1, 
                    article: 'WB12345678', 
                    title: 'Платье летнее с цветочным принтом', 
                    oldPrice: 3499, 
                    newPrice: 2099, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1595777457583-95e059d581b8?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/12345678/detail.aspx'
                },
                { 
                    id: 2, 
                    article: 'WB23456789', 
                    title: 'Джинсы скинни с высокой талией', 
                    oldPrice: 4299, 
                    newPrice: 2579, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1541099649105-f69ad21f3246?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/23456789/detail.aspx'
                },
                { 
                    id: 3, 
                    article: 'WB34567890', 
                    title: 'Блузка офисная белая', 
                    oldPrice: 2299, 
                    newPrice: 1379, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1583394838336-acd977736f90?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/34567890/detail.aspx'
                },
                { 
                    id: 4, 
                    article: 'WB45678901', 
                    title: 'Кардиган из мягкой пряжи', 
                    oldPrice: 3199, 
                    newPrice: 1919, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/45678901/detail.aspx'
                },
                { 
                    id: 5, 
                    article: 'WB56789012', 
                    title: 'Юбка-карандаш черная', 
                    oldPrice: 2799, 
                    newPrice: 1679, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1552902865-b72c031ac5ea?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/56789012/detail.aspx'
                },
                { 
                    id: 6, 
                    article: 'WB67890123', 
                    title: 'Свитшот оверсайз с принтом', 
                    oldPrice: 1899, 
                    newPrice: 1139, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1576566588028-4147f3842f27?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/67890123/detail.aspx'
                }
            ],
            // Товары для женщин - Обувь
            'women-shoes': [
                { 
                    id: 7, 
                    article: 'WB78901234', 
                    title: 'Туфли лодочки черные на каблуке', 
                    oldPrice: 4599, 
                    newPrice: 2759, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1543163521-1bf539c55dd2?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/78901234/detail.aspx'
                },
                { 
                    id: 8, 
                    article: 'WB89012345', 
                    title: 'Кроссовки белые спортивные', 
                    oldPrice: 3899, 
                    newPrice: 2339, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/89012345/detail.aspx'
                }
            ],
            // Товары для женщин - Нижнее белье
            'women-lingerie': [
                { 
                    id: 9, 
                    article: 'WB90123456', 
                    title: 'Комплект белья кружевной', 
                    oldPrice: 2899, 
                    newPrice: 1739, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1585487000160-6eb9ce6b5a74?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/90123456/detail.aspx'
                },
                { 
                    id: 10, 
                    article: 'WB01234567', 
                    title: 'Бюстгальтер бежевый бесшовный', 
                    oldPrice: 1499, 
                    newPrice: 899, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1585155770447-2f66e2a397b5?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/01234567/detail.aspx'
                }
            ],
            
            // Товары для мужчин
            'men-clothing': [
                { 
                    id: 11, 
                    article: 'WB11223344', 
                    title: 'Рубашка офисная голубая', 
                    oldPrice: 2599, 
                    newPrice: 1559, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1596755094514-f87e34085b2c?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/11223344/detail.aspx'
                },
                { 
                    id: 12, 
                    article: 'WB22334455', 
                    title: 'Джинсы прямые синие', 
                    oldPrice: 3899, 
                    newPrice: 2339, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1542272604-787c3835535d?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/22334455/detail.aspx'
                }
            ],
            'men-shoes': [
                { 
                    id: 13, 
                    article: 'WB33445566', 
                    title: 'Туфли классические черные', 
                    oldPrice: 4999, 
                    newPrice: 2999, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1611591437281-460bfbe1220a?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/33445566/detail.aspx'
                }
            ],
            'men-lingerie': [
                { 
                    id: 14, 
                    article: 'WB44556677', 
                    title: 'Комплект нижнего белья хлопок', 
                    oldPrice: 1299, 
                    newPrice: 779, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1582555172866-f73bb12a2ab3?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/44556677/detail.aspx'
                }
            ],
            
            // Товары для детей
            'children-clothing': [
                { 
                    id: 15, 
                    article: 'WB55667788', 
                    title: 'Комбинезон для девочки розовый', 
                    oldPrice: 1999, 
                    newPrice: 1199, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1519238263530-99bdd11df2ea?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/55667788/detail.aspx'
                }
            ],
            'children-shoes': [
                { 
                    id: 16, 
                    article: 'WB66778899', 
                    title: 'Кроссовки детские светящиеся', 
                    oldPrice: 2299, 
                    newPrice: 1379, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/66778899/detail.aspx'
                }
            ],
            'children-toys': [
                { 
                    id: 17, 
                    article: 'WB77889900', 
                    title: 'Конструктор развивающий 250 деталей', 
                    oldPrice: 1599, 
                    newPrice: 959, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1587654780298-8c6d6b2c8b2a?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/77889900/detail.aspx'
                }
            ],
            
            // Прочие товары
            'other-misc': [
                { 
                    id: 18, 
                    article: 'WB88990011', 
                    title: 'Кухонный набор посуды 12 предметов', 
                    oldPrice: 3499, 
                    newPrice: 2099, 
                    discount: 40, 
                    image: 'https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80',
                    wbLink: 'https://www.wildberries.ru/catalog/88990011/detail.aspx'
                }
            ]
        };
        
        // Заголовки категорий
        const categoryTitles = {
            'women-clothing': 'Для женщин - Одежда',
            'women-shoes': 'Для женщин - Обувь',
            'women-lingerie': 'Для женщин - Нижнее белье',
            'men-clothing': 'Для мужчин - Одежда',
            'men-shoes': 'Для мужчин - Обувь',
            'men-lingerie': 'Для мужчин - Нижнее белье',
            'children-clothing': 'Для детей - Одежда',
            'children-shoes': 'Для детей - Обувь',
            'children-toys': 'Для детей - Игрушки',
            'other-misc': 'Прочие товары'
        };
        
        // Текущая активная категория
        let currentCategory = 'women-clothing';
        
        // Инициализация при загрузке страницы
        document.addEventListener('DOMContentLoaded', function() {
            // Загружаем товары для начальной категории
            loadProducts(currentCategory);
            
            // Назначаем обработчики для основных вкладок
            document.querySelectorAll('.main-tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    const tabId = this.getAttribute('data-tab');
                    activateMainTab(tabId);
                });
            });
            
            // Назначаем обработчики для подвкладок
            document.querySelectorAll('.sub-tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    const subtabId = this.getAttribute('data-subtab');
                    activateSubTab(subtabId);
                });
            });
            
            // Загружаем данные из внешнего источника (имитация)
            simulateExternalDataLoad();
        });
        
        // Активация основной вкладки
        function activateMainTab(tabId) {
            // Обновляем активную основную вкладку
            document.querySelectorAll('.main-tab').forEach(tab => {
                tab.classList.remove('active');
            });
            document.querySelector(`.main-tab[data-tab="${tabId}"]`).classList.add('active');
            
            // Показываем соответствующие подвкладки
            document.querySelectorAll('.sub-tab').forEach(subtab => {
                if (subtab.getAttribute('data-parent') === tabId) {
                    subtab.style.display = 'block';
                } else {
                    subtab.style.display = 'none';
                }
            });
            
            // Активируем первую подвкладку в этой категории
            const firstSubtab = document.querySelector(`.sub-tab[data-parent="${tabId}"]`);
            if (firstSubtab) {
                activateSubTab(firstSubtab.getAttribute('data-subtab'));
            }
        }
        
        // Активация подвкладки
        function activateSubTab(subtabId) {
            // Обновляем активную подвкладку
            document.querySelectorAll('.sub-tab').forEach(tab => {
                tab.classList.remove('active');
            });
            document.querySelector(`.sub-tab[data-subtab="${subtabId}"]`).classList.add('active');
            
            // Обновляем текущую категорию
            currentCategory = subtabId;
            
            // Обновляем заголовок категории
            const categoryTitle = document.querySelector('.category-title');
            categoryTitle.textContent = categoryTitles[subtabId] || 'Товары';
            
            // Загружаем товары для этой категории
            loadProducts(subtabId);
        }
        
        // Загрузка товаров для категории
        function loadProducts(category) {
            const container = document.getElementById('products-container');
            
            // Показываем индикатор загрузки
            container.innerHTML = '<div class="loading"><i class="fas fa-spinner fa-spin"></i> Загрузка товаров...</div>';
            
            // Имитируем задержку загрузки
            setTimeout(() => {
                const products = productsData[category] || [];
                
                if (products.length === 0) {
                    container.innerHTML = `
                        <div class="empty-category">
                            <i class="fas fa-box-open"></i>
                            <p>В этой категории пока нет товаров</p>
                            <p>Но скоро появятся!</p>
                        </div>
                    `;
                    return;
                }
                
                // Генерируем HTML для товаров
                let productsHTML = '';
                
                products.forEach(product => {
                    productsHTML += `
                        <div class="product-card">
                            <img src="${product.image}" alt="${product.title}" class="product-img">
                            <div class="product-info">
                                <h3 class="product-title">${product.title}</h3>
                                <div class="product-article">Артикул: ${product.article}</div>
                                <div class="product-price">
                                    <div>
                                        <div class="old-price">${product.oldPrice} руб.</div>
                                        <div class="new-price">${product.newPrice} руб.</div>
                                    </div>
                                    <div class="discount-tag">-${product.discount}%
