 # juiceplustienda-
Juiceplustienda 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JuicePlusTienda - Catálogo de Productos</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 0; padding: 0;
    background: #f5f9f8;
    color: #333;
  }
  header {
    background: #2a9d8f;
    color: white;
    padding: 20px 0;
    text-align: center;
  }
  nav {
    background: #264653;
    display: flex;
    justify-content: center;
    gap: 30px;
    padding: 12px 0;
  }
  nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    font-size: 1.1rem;
  }
  nav a:hover {
    text-decoration: underline;
  }
  .container {
    max-width: 900px;
    margin: 30px auto;
    padding: 0 20px;
  }
  h2 {
    color: #264653;
    margin-bottom: 15px;
  }
  .product-list {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(260px,1fr));
    gap: 20px;
  }
  .product-card {
    background: white;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgb(0 0 0 / 0.1);
    padding: 15px;
    text-align: center;
    transition: transform 0.2s ease;
  }
  .product-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 6px 15px rgb(0 0 0 / 0.15);
  }
  .product-card img {
    max-width: 120px;
    margin-bottom: 15px;
  }
  .product-card h3 {
    margin: 0 0 10px;
    color: #2a9d8f;
  }
  .product-card p {
    font-size: 0.9rem;
    margin-bottom: 10px;
    color:
