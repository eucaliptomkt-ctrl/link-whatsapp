# link-whatsapp<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Redirecionando...</title>
</head>
<body>
    <script>
    var vendedores = [
        '5591984090590',
        '5534988190999'
    ];
    var msg = encodeURIComponent('Olá, tenho dúvidas sobre o InventarIA');
    var numero = vendedores[Math.floor(Math.random() * vendedores.length)];
    window.location.href = 'https://api.whatsapp.com/send?phone=' + numero + '&text=' + msg;
    </script>
    <p>Redirecionando para o WhatsApp...</p>
</body>
</html>
