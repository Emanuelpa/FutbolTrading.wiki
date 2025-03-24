## 1. Download PDF:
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
<title>{{__('Purchase.purchase_invoice')}}</title>
</head>
<body>
    <p>{{__('Purchase.order_number')}}: {{ $order->getId() }}</p>
    <p>{{__('Purchase.date')}}: {{ $order->created_at }}</p>
    <p>{{__('Purchase.total')}}: ${{ number_format($order->getTotal(), 2) }}</p>
</body>
</html>
```

## 2. You can view your order history and search for an identifier in a search bar.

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
        $viewData['item_id'] = __('MyAccount.item_id');
        $viewData['product_name'] = __('MyAccount.product_name');
        $viewData['price'] = __('MyAccount.price');
        $viewData['quantity'] = __('MyAccount.quantity');
        $viewData['date'] = __('MyAccount.date');
        $viewData['total'] = __('MyAccount.total');
        $viewData['payment_method'] = __('MyAccount.payment_method');

        $searchTerm = $request->input('search');
        $query = Order::with(['items.card'])->where('user', Auth::user()->getId());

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

### View for this function: myaccount/orders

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
    <b>{{__('MyAccount.date')}}</b> {{ $order->getCreatedAt() }}<br /> 
    <b>{{__('MyAccount.total')}}:</b> ${{ $order->getTotal() }}<br />
    <b>{{__('MyAccount.payment_method')}}</b> {{ $order->getPaymentMethod() }}<br />
    <table class="table table-bordered table-striped text-center mt-3"> 
      <thead> 
        <tr> 
          <th scope="col">{{__('MyAccount.item_id')}}</th> 
          <th scope="col">{{__('MyAccount.product_name')}}</th> 
          <th scope="col">{{__('MyAccount.price')}}</th> 
          <th scope="col">{{__('MyAccount.quantity')}}</th> 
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

## 3. Search cards:
This functionality allows users to search for a specific card.
### Controller for this function: CardController
```php
    public function search(Request $request)
    {
        $query = $request->input('query');
        $cards = Card::where('name', 'LIKE', "%{$query}%")->get();

        $viewData = [];
        $viewData['title'] = 'Search Results';
        $viewData['subtitle'] = 'Results for "'.$query.'"';
        $viewData['cards'] = $cards;
    
        return view('card.index')->with('viewData', $viewData);
    }    
```
### View for this function: card/index
```php
@extends('layouts.app')
@section('title', __('Card.title'))
@section('content')
<div class="container">
  <h1 class="text-white">{{ $viewData['title'] }}</h1>
  <h3 class="text-white">{{ $viewData['subtitle'] }}</h3>

  <form action="{{ route('card.search') }}" method="GET" class="d-flex mb-4">
    <input type="text" name="query" class="form-control text-dark me-2" placeholder="{{ __('card.search_cards') }}" required>
    <button type="submit" class="btn btn-primary">{{ __('card.search') }}</button>
  </form>

  @if ($viewData['cards']->isEmpty())
    <p class="text-white">{{ __('card.no_results') }}</p>
  @else
    <div class="row">
      @foreach ($viewData['cards'] as $card)
        <div class="col-md-4">
          <div class="card mb-4 bg-dark text-white">
            <img src="{{ asset('storage/' . $card->getImage()) }}" class="img-fluid rounded-top" alt="{{ $card->getName() }}" style="width: 100%; height: auto;">
            <div class="card-body bg-dark">
              <h5 class="card-title text-uppercase fw-bold">{{ $card->getName() }}</h5>
              <p class="card-text">{{ __('card.description_index') }} {{ $card->getDescription() }}</p>
              <p class="card-text"><strong>{{ __('card.price_index') }}</strong> ${{ number_format($card->getPrice(), 2) }}</p>
              <div class="d-flex">
                <a href="{{ route('card.show', $card->getId()) }}" class="btn btn-primary me-2">
                  <i class="fa-solid fa-eye"></i> {{ __('card.details') }}
                </a>
                <form method="POST" action="{{ route('wishlist.add', $card->getId()) }}">
                  @csrf
                  <button type="submit" class="btn btn-success">
                    <i class="fa-solid fa-heart"></i> {{ __('card.wishlist') }}
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      @endforeach
    </div>
  @endif
</div>
@endsection
```

## 4. Filter trade products (Marketplace) by type:
This function allows users to filter the marketplace by types.

### Controller for this function: TradeProductController
```php
    public function filterByType(Request $request)
    {
        $type = $request->input('type');

        $viewData = [];
        $viewData['title'] = __('TradeProduct.tradeItem');
        $viewData['subtitle'] = __('TradeProduct.available');
        $viewData['description'] = __('TradeProduct.filtered_by').' '.$type;

        $query = TradeProduct::where('user', '!=', Auth::id());

        if (! empty($type)) {
            $query->where('type', $type);
        }
        $viewData['tradeProducts'] = $query->get();

        return view('tradeProduct.index')->with('viewData', $viewData);
    }
```
### View for this function: tradeProduct/index
```php
@extends('layouts.app')
@section('title', $viewData["title"])
@section('subtitle', $viewData["subtitle"])
@section('content')

<div class="row w-100">
    <h4 class="text-center mb-5">{{ $viewData["subtitle"] }}</h4>
    <form action="{{ route('tradeProduct.filter') }}" method="GET" class="d-flex mb-4">
        <select name="type" class="form-control me-2 text-dark bg-white">
            <option value="card" {{ request('type') == 'card' ? 'selected' : '' }}>{{ __('TradeProduct.card') }}</option>
            <option value="clothes" {{ request('type') == 'clothes' ? 'selected' : '' }}>{{ __('TradeProduct.clothes') }}</option>
            <option value="exclusive" {{ request('type') == 'exclusive' ? 'selected' : '' }}>{{ __('TradeProduct.exclusive') }}</option>
            <option value="signed item" {{ request('type') == 'signed item' ? 'selected' : '' }}>{{ __('TradeProduct.signed') }}</option>
            <option value="virtual item" {{ request('type') == 'virtual item' ? 'selected' : '' }}>{{ __('TradeProduct.virtual') }}</option>
        </select>
        <button type="submit" class="btn btn-primary">{{ __('TradeProduct.filter') }}</button>
    </form>
    @if ($viewData["tradeProducts"])
    @foreach ($viewData["tradeProducts"] as $tradeProduct)
    <div class="col-md-6 col-lg-6 mb-3">
        <div class="card mb-3 w-100 bg-dark">
            <div class="row g-2">
                <div class="col-md-4">
                    <img src="{{ asset('storage/' . $tradeProduct->getImage()) }}" class="img-fluid rounded-start"
                        alt="{{ $tradeProduct->getName() }}" style="width: 100%; height: auto;">
                </div>
                <div class="col-md-8">
                    <div class="card-body bg-dark">
                        <h5 class="card-title text-uppercase fw-bold">{{ $tradeProduct->getName() }}</h5>
                        <p class="card-text text-white"><i class="fa-solid fa-filter"> </i> {{ $tradeProduct->getType() }}
                        </p>
                        <p class="card-text text-white"><i class="fa-solid fa-user"> </i>
                            {{ $tradeProduct->getUser()->getName() }}
                        </p>
                        <p class="card-text text-white"><i class="fa-solid fa-money-bill">
                            </i> {{ $tradeProduct->getOfferType() }}</p>
                        <p class="card-text fw-lighter "><small class="text-white">{{ __('TradeProduct.published_on') }}
                                {{ $tradeProduct->getCreatedAt() }}</small></p>
                        <a href="{{ route('tradeProduct.show', ['id'=> $tradeProduct->getId()]) }}"
                            class="btn btn-primary active">{{ __('TradeProduct.see_more') }}</a>
                    </div>
                </div>
            </div>
        </div>
    </div>
    @endforeach
    @else
    <p>{{ __('TradeProduct.no_product') }}</p>
    @endif
</div>

@endsection
```