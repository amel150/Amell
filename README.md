<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Biodata - Kamelia Rusdiyanto</title>
    <!-- Google Font & Font Awesome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Quicksand', sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(145deg, #f7e9f0 0%, #f0d9e7 100%);
            padding: 1.5rem;
        }

        .card {
            max-width: 480px;
            width: 100%;
            background: rgba(255, 255, 255, 0.75);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-radius: 2.5rem;
            padding: 2rem 2rem 2.2rem;
            box-shadow: 0 25px 45px -10px rgba(120, 50, 80, 0.25),
                        0 8px 20px rgba(0, 0, 0, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.4);
            transition: transform 0.25s ease;
        }

        .card:hover {
            transform: translateY(-6px);
        }

        /* Avatar & header */
        .avatar-wrapper {
            display: flex;
            justify-content: center;
            margin-bottom: 0.5rem;
        }

        .avatar {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            background: linear-gradient(135deg, #f8b0d0, #d47b9e);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 3.4rem;
            font-weight: 600;
            color: #fff;
            box-shadow: 0 12px 25px -8px rgba(180, 70, 120, 0.4);
            border: 4px solid rgba(255, 255, 255, 0.6);
            transition: 0.2s;
        }

        .avatar i {
            filter: drop-shadow(0 4px 6px rgba(0,0,0,0.1));
        }

        .name-title {
            text-align: center;
            margin: 0.5rem 0 0.2rem;
        }

        .name-title h1 {
            font-size: 2rem;
            font-weight: 700;
            color: #3d1f2c;
            letter-spacing: 0.5px;
        }

        .name-title .subhead {
            font-size: 0.9rem;
            font-weight: 500;
            color: #7a4d61;
            background: rgba(215, 150, 180, 0.25);
            display: inline-block;
            padding: 0.25rem 1.2rem;
            border-radius: 30px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.3);
            margin-top: 4px;
        }

        /* Divider */
        .divider {
            width: 70px;
            height: 3px;
            background: linear-gradient(90deg, #d47b9e, #f3b3cc);
            margin: 1rem auto 1.2rem;
            border-radius: 10px;
        }

        /* Info grid */
        .info-grid {
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
            margin-bottom: 1.8rem;
        }

        .info-item {
            display: flex;
            align-items: center;
            background: rgba(255, 240, 245, 0.5);
            padding: 0.7rem 1.2rem;
            border-radius: 40px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.5);
            transition: 0.15s;
        }

        .info-item:hover {
            background: rgba(255, 230, 240, 0.7);
            border-color: #d47b9e;
        }

        .info-item .icon {
            width: 34px;
            font-size: 1.25rem;
            color: #a85478;
            text-align: center;
            margin-right: 0.8rem;
        }

        .info-item .label {
            font-weight: 600;
            color: #3d1f2c;
            min-width: 65px;
            font-size: 0.9rem;
        }

        .info-item .value {
            font-weight: 500;
            color: #2b1720;
            word-break: break-word;
            font-size: 0.95rem;
        }

        .info-item .value .highlight {
            background: rgba(212, 123, 158, 0.15);
            padding: 0.1rem 0.5rem;
            border-radius: 20px;
            font-weight: 600;
        }

        /* Motivasi special */
        .motivasi-box {
            background: linear-gradient(135deg, rgba(212, 123, 158, 0.12), rgba(243, 179, 204, 0.18));
            border-radius: 30px;
            padding: 0.9rem 1.5rem;
            margin: 0.2rem 0 1.5rem;
            border-left: 4px solid #d47b9e;
            backdrop-filter: blur(4px);
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }

        .motivasi-box i {
            font-size: 1.5rem;
            color: #b05a7e;
        }

        .motivasi-box .motivasi-text {
            font-style: italic;
            font-weight: 500;
            color: #3d1f2c;
            font-size: 0.95rem;
        }

        .motivasi-box .motivasi-text span {
            font-weight: 700;
            color: #a33f66;
        }

        /* Tombol proyek */
        .btn-wrapper {
            display: flex;
            justify-content: center;
            margin-top: 0.2rem;
        }

        .btn-proyek {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.7rem;
            background: linear-gradient(135deg, #c26b90, #a85478);
            color: #fff;
            font-weight: 600;
            font-size: 1.05rem;
            padding: 0.9rem 2.4rem;
            border-radius: 60px;
            border: none;
            box-shadow: 0 10px 20px -8px rgba(160, 70, 110, 0.4);
            text-decoration: none;
            transition: 0.2s;
            letter-spacing: 0.3px;
            cursor: pointer;
            width: 100%;
            justify-content: center;
        }

        .btn-proyek i {
            font-size: 1.2rem;
            transition: transform 0.2s;
        }

        .btn-proyek:hover {
            background: linear-gradient(135deg, #b85b82, #94486b);
            transform: scale(1.02);
            box-shadow: 0 14px 28px -10px rgba(160, 70, 110, 0.5);
        }

        .btn-proyek:hover i {
            transform: translateX(4px);
        }

        .btn-proyek:active {
            transform: scale(0.97);
        }

        /* footer kecil */
        .footer-note {
            text-align: center;
            margin-top: 1.6rem;
            font-size: 0.7rem;
            color: #a06a80;
            letter-spacing: 0.5px;
            opacity: 0.7;
        }

        /* Responsive */
        @media (max-width: 420px) {
            .card {
                padding: 1.5rem 1.2rem;
            }
            .info-item .label {
                min-width: 55px;
                font-size: 0.8rem;
            }
            .info-item .value {
                font-size: 0.85rem;
            }
            .name-title h1 {
                font-size: 1.7rem;
            }
            .btn-proyek {
                font-size: 0.95rem;
                padding: 0.8rem 1.5rem;
            }
            .motivasi-box .motivasi-text {
                font-size: 0.85rem;
            }
        }
    </style>
</head>
<body>
    <div class="card">
        <!-- Avatar -->
        <div class="avatar-wrapper">
            <div class="avatar">
                <i class="fas fa-user-astronaut"></i>
            </div>
        </div>

        <!-- Nama & sub -->
        <div class="name-title">
            <h1>Kamelia Rusdiyanto</h1>
            <div class="subhead">
                <i class="fas fa-star" style="margin-right: 4px; font-size: 0.7rem;"></i> 
                &#35;FutureTranslator
            </div>
        </div>

        <div class="divider"></div>

        <!-- Informasi biodata -->
        <div class="info-grid">
            <div class="info-item">
                <span class="icon"><i class="fas fa-calendar-alt"></i></span>
                <span class="label">Tanggal Lahir</span>
                <span class="value"><span class="highlight">19/01/2011</span></span>
            </div>
            <div class="info-item">
                <span class="icon"><i class="fas fa-heart"></i></span>
                <span class="label">Hobi</span>
                <span class="value">Menonton <span style="font-weight:300; margin-left:4px;">&#128250;</span></span>
            </div>
            <div class="info-item">
                <span class="icon"><i class="fas fa-bullseye"></i></span>
                <span class="label">Cita-cita</span>
                <span class="value">Translator <span style="font-weight:300; margin-left:4px;">&#127758;</span></span>
            </div>
        </div>

        <!-- Motivasi -->
        <div class="motivasi-box">
            <i class="fas fa-quote-left"></i>
            <div class="motivasi-text">
                <span>“</span> Jangan pernah menyerah melewati rintangan <span>”</span>
            </div>
        </div>

        <!-- Tombol Proyek -->
        <div class="btn-wrapper">
            <a href="https://github.com/amel150/Aqua-blast.git" target="_blank" class="btn-proyek">
                <i class="fab fa-github"></i> Lihat Proyek
                <i class="fas fa-arrow-right" style="font-size: 0.9rem;"></i>
            </a>
        </div>

        <div class="footer-note">
            <i class="fas fa-code"></i> built with &#9829;
        </div>
    </div>
</body>
</html>
