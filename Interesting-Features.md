1. Download PDF:
 This functionality was integrated into the card purchasing flow, allowing the user to download their order in PDF format.

```html
<h2>Download PDF</h2>
<p>This functionality was integrated into the card purchasing flow, allowing the user to download their order in PDF format.</p>

<h3>Controller for this function: <code>CartController</code></h3>

<pre><code class="language-php">
public function downloadInvoice($id)
{
    $order = Order::findOrFail($id);
    $cardsInCart = Card::findMany(explode(', ', $order->item));
    $cardsInSession = session('cards');

    $quantities = [];
    if ($cardsInSession) {
        foreach ($cardsInCart as $card) {
            if (isset($cardsInSession[$card->getId()])) {
                $quantities[$card->getId()] = $cardsInSession[$card->getId()];
            } else {
                $quantities[$card->getId()] = 1;
            }
        }
    } else {
        foreach ($cardsInCart as $card) {
            $quantities[$card->getId()] = 1;
        }
    }

    $pdf = Pdf::loadView('cart.invoice', [
        'order' => $order,
        'cards' => $cardsInCart,
        'quantities' => $quantities,
    ]);

    return $pdf->download('factura_'.$order->getId().'.pdf');
}
</code></pre>

<h3>View for this function: <code>cart/invoice</code></h3>

<pre><code class="language-html">
<!DOCTYPE html>
<html>
<head>
    <title>Factura de Compra</title>
</head>
<body>
    <h1>Factura de Compra</h1>
    <p>Número de Orden: {{ $order->getId() }}</p>
    <p>Fecha: {{ $order->created_at }}</p>
    <p>Total: ${{ number_format($order->getTotal(), 2) }}</p>
</body>
</html>
</code></pre>


2. See your orders 

Controller for this function: 
View for this function:

3. 



4. 