1. Download PDF:
 This functionality was integrated into the card purchasing flow, allowing the user to download their order in PDF format.


### Controller for this function: CartController

```php
public function downloadInvoice(string $id): Response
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
```
### View for this function: cart/invoice

```php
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
```

2. You can view your order history and search for an identifier in a search bar.

Controller for this function: MyAccountController

```php
<?php

namespace App\Http\Controllers;

use App\Models\Order;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

class MyAccountController extends Controller
{
    public function orders(Request $request): View
    {
        $viewData = [];
        $viewData['title'] = __('MyAccount.title');
        $viewData['subtitle'] = __('MyAccount.subtitle');
        $viewData['order'] = __('MyAccount.order');
        $viewData['not_purchased'] = __('MyAccount.not_purchased');

        $searchTerm = $request->input('search');
        $query = Order::with(['items.card'])->where('user_id', Auth::user()->getId());

        if ($searchTerm) {
            $query->where(function ($q) use ($searchTerm) {
                $q->where('id', 'like', '%'.$searchTerm.'%')
                    ->orWhere('paymentMethod', 'like', '%'.$searchTerm.'%');
            });
        }
        $viewData['orders'] = $query->get();

        return view('myaccount.orders')->with('viewData', $viewData);
    }
}
```

View for this function: myaccount/orders

```php
@extends('layouts.app') 
@section('title', $viewData["title"]) 
@section('subtitle', $viewData["subtitle"]) 
@section('content') 

<form action="{{ route('myaccount.orders') }}" method="GET" class="mb-4">
    <div class="input-group">
        <input type="text" name="search" class="form-control" placeholder="search ID" value="{{ request('search') }}" style="color: black; background-color: white; caret-color: black;">
        <button type="submit" class="btn btn-primary">Search</button>
    </div>
</form>

@forelse ($viewData["orders"] as $order) 
<div class="card mb-4"> 
  <div class="card-header text-dark"> 
  {{__('MyAccount.order')}} {{ $order->getId() }} 
  </div> 
  <div class="card-body text-dark"> 
    <b>Date:</b> {{ $order->getCreatedAt() }}<br /> 
    <b>Total:</b> ${{ $order->getTotal() }}<br />
    <b>Método de Pago:</b> {{ $order->getPaymentMethod() }}<br />
    <table class="table table-bordered table-striped text-center mt-3"> 
      <thead> 
        <tr> 
          <th scope="col">Item ID</th> 
          <th scope="col">Product Name</th> 
          <th scope="col">Price</th> 
          <th scope="col">Quantity</th> 
        </tr> 
      </thead> 
      <tbody> 
        @foreach ($order->getItems() as $item) 
        <tr> 
          <td>{{ $item->getId() }}</td> 
          <td> 
            <a class="link-success" href="{{ route('card.show', ['id'=> $item->getCard()->getId()]) }}"> 
              {{ $item->getCard()->getName() }} 
            </a> 
          </td> 
          <td>${{ $item->getSubtotal() }}</td> 
          <td>{{ $item->getQuantity() }}</td> 
        </tr> 
        @endforeach 
      </tbody> 
    </table> 
  </div> 
</div> 
@empty 
<div class="alert alert-danger" role="alert"> 
{{__('MyAccount.not_purchased')}}
</div> 
@endforelse 
@endsection

```

3. Search cards:
This functionality allows users to search for a specific card.



4. 