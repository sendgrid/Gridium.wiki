Welcome to the Gridium wiki!


## Rspec Guidelines

### Avoid deep nesting and sibling root describe blocks.

Bad
```
i_am_jacks_spec.rb
describe 'jack' do
  describe 'as a jack\s' do
    describe 'medulla' do
      context 'with an oblongata' do
        it 'makes me' do
          #expect(me).to chuckle
          #expect(me).to rewatch 
describe 'jill' do
  #and so on
```
Good
```
i_am_jacks_spec.rb
describe 'i am jack\s' do
  describe 'medulla oblongata' do
    context 'when i think about it' do
      it 'makes me chuckle' do
        #expect(me).to chuckle
      it 'makes me want to rewatch the movie' do
        #expect(me).to rewatch
```

### Avoid large spec files. Use shared context to break up large specs.

Bad

`over 500 lines`

Good

`under 500 lines`

### Set variables with let; use let! for immediate instantiation

Bad

```
describe 'i am jack\s' do
  before :each do
    first_rule = Rule.new
  end
  describe 'medulla oblongata' do
```

Good

```
describe 'i am jack\s' do
  let(:first_rule) {Rule.new}
  describe 'medulla oblongata' do
```
### One expect per test
Bad

```
it 'rules of fight club' do
  expect(first_rule).to eq 'You do not talk about Fight Club.'
  expect(second_rule).to eq 'You do NOT talk about Fight Club.'
```

Good

```
describe 'rules of fight club' do
  it 'first rule of fight club' do
    expect(first_rule).to eq 'You do not talk about Fight Club.'
  it 'second rule of fight club' do
    expect(second_rule).to eq 'You do NOT talk about Fight Club.'
```


### Use appropriate matchers

Bad

```
  it 'first rule of fight club' do
    expect(first_rule == 'You do not talk about Fight Club.').to eq true
  it 'second rule of fight club' do
    expect(second_rule).to include 'Fight Club'
```

Good

```
  it 'first rule of fight club' do
    expect(first_rule).to eq 'You do not talk about Fight Club.'
  it 'second rule of fight club' do
    expect(second_rule).to eq 'You do NOT talk about Fight Club.'
```