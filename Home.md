## 数据存储结构：
```javascript
var Item = new Schema({
  name: String,
  unit: String,
  brand: String,
  price: Number,
  leftNumber: Number,
  saleNumber: {type: Number, default: 0},
  imageUrl: String,
  description: String,
  state: {type: String, default: 'new'},
  mainCategory: {type: Schema.ObjectId, ref: 'MainCategory'},
  childCategories: [{type: Schema.ObjectId, ref: 'ChildCategory'}],
  specification: String
});

var User = new Schema({
  name: {type: String, unique: true},
  password: String,
  phoneNumber: Number,
  address: String,
  email: String,
  cart: {type: Schema.ObjectId, ref: 'Cart'},
  indents: [{
    indent: {type: Schema.ObjectId, ref: 'Indent'}
  }]
});

var Indent = new Schema({
  user: {type: Schema.ObjectId, ref: 'User'},

  items: [{
    item: {type: Schema.ObjectId, ref: 'Item'},
    number: Number
  }],
  date: Date,
  isPaid: {type: Boolean, default: false}
});

var Cart = new Schema({
  user: {type: Schema.ObjectId, ref: 'User'},
  cartItems: [{
    item: {type: Schema.ObjectId, ref: 'Item'},
    number: Number,
    indented: {type: Boolean, default: false}
  }]
});

var MainCategory = new Schema({
  name: String,
  childCategories: [{
    type: Schema.ObjectId,
    ref: 'ChildCategory'
  }]
});

var ChildCategory = new Schema({
  name: String,
  superCategory: {
    type: Schema.ObjectId,
    ref: 'MainCategory'
  }
});
```