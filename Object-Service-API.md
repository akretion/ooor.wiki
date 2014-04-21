## Finders

### Basic finders

```ruby
ProductProduct.find 1
#=> <ProductProduct id: 1 ...
ProductProduct.find [1,2]
#=> [<ProductProduct id: 1 ..., <ProductProduct id: 2
ProductProduct.find [1]
ProductProduct.find :all
ProductProduct.find :last
ProductProduct.find :first
```

### OpenERP domain support (same as OpenERP)

```ruby
ResPartner.find(:all, :domain=>[['supplier', '=', 1],['active','=',1]])
#More subtle now, remember OpenERP use a kind of inverse polish notation for complex domains,
#here we look for a product in category 1 AND which name is either 'PC1' OR 'PC2':
ProductProduct.find(:all, :domain=>[['categ_id','=',1],'|',['name', '=', 'PC1'],['name','=','PC2']])
```

### Relational Algebra emulation
(see http://www.slideshare.net/brynary/arel-ruby-relational-algebra)

```ruby
ResCountry.first
ResCountry.last
ResCountry.all
```

```ruby
ResCountry.where(:code => 'FR').first
ResCountry.offset(10).limit(2).all
ResCountry.context(:lang => 'pt_BR').first
```

## CRUD / Persistence


## Search

## Workflow

## 'onchange' events

## Arbitrary methods

## Reports