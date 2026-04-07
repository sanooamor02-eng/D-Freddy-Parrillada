<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Cocina Restaurante | Sabor Dominicano</title>
    <style>
        :root {
            --primary: #d32f2f; /* Rojo criollo */
            --secondary: #fbc02d; /* Amarillo sazón */
            --dark: #212121;
            --light: #f5f5f5;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            margin: 0;
            color: var(--dark);
            background-color: var(--light);
        }

        header {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                        url('https://images.unsplash.com/photo-1543353071-10c8ba85a904?auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 100px 20px;
        }

        .container {
            max-width: 900px;
            margin: auto;
            padding: 20px;
        }

        .btn {
            display: inline-block;
            background: var(--primary);
            color: white;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            margin: 10px;
            transition: 0.3s;
        }

        .btn:hover {
            background: #b71c1c;
        }

        section {
            background: white;
            padding: 30px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        h2 {
            color: var(--primary);
            border-bottom: 2px solid var(--secondary);
            display: inline-block;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            text-align: left;
            padding: 12px;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--light);
        }

        .footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9em;
            color: #666;
        }
    </style>
</head>
<body>

<header>
    <h1>La Cocina Restaurante</h1>
    <p>El auténtico sabor del hogar en el corazón de Santo Domingo Este</p>
    <a href="#menu" class="btn">Ver Menú</a>
    <a href="https://www.google.com/maps/search/?api=1&query=F5P6%2B68+Santo+Domingo+Este" target="_blank" class="btn" style="background: var(--secondary); color: var(--dark);">Cómo Llegar</a>
</header>

<div class="container">
    <section id="sobre-nosotros">
        <h2>🇩🇴 Nuestra Esencia</h2>
        <p>En <strong>La Cocina Restaurante</strong>, nos especializamos en llevar a tu mesa la esencia de la gastronomía dominicana. Con ingredientes frescos y recetas tradicionales, cada plato es una invitación a disfrutar del verdadero sazón criollo.</p>
    </section>

    <section id="menu">
        <h2>📋 Menú Destacado</h2>
        <table>
            <thead>
                <tr>
                    <th>Plato</th>
                    <th>Precio</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Res Guisada</strong><br><small>Carne tierna en salsa estilo criollo</small></td>
                    <td>RD$375</td>
                </tr>
                <tr>
                    <td><strong>Pollo Frito</strong><br><small>Crujiente y sazonado a la perfección</small></td>
                    <td>RD$450</td>
                </tr>
                <tr>
                    <td><strong>Bistec Encebollado</strong><br><small>Filete jugoso con cebollas caramelizadas</small></td>
                    <td>RD$635</td>
                </tr>
                <tr>
                    <td><strong>Mondongo</strong><br><small>Especialidad de la casa a fuego lento</small></td>
                    <td>RD$625</td>
                </tr>
            </tbody>
        </table>
    </section>

    <section id="contacto">
        <h2>📍 Ubicación y Pedidos</h2>
        <p><strong>Dirección:</strong> Av. Marcos Del Rosario #210, Los Mina / Ensanche Ozama.</p>
        <p><strong>Horario:</strong> Lunes a Domingo - 8:00 AM a 10:00 PM</p>
        <p>Encuéntranos en: <strong>Uber Eats</strong> y <strong>PedidosYa</strong></p>
    </section>
</div>

<div class="footer">
    <p>&copy; 2024 La Cocina Restaurante - Santo Domingo Este</p>
</div>

</body>
</html> 
