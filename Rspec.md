## Rspec Guidelines

### Use `describe`, `context`, and `it` appropriately

Even though `describe` and `context` are functionally the same, they are contextually different.

`describe`s are for **things**, such as a feature.

`context`s are for **states**, such as "when I click a button" or "when I receive a 404". The `before` statement should execute whatever the `context` is expressing.

`it`s should always start with "should" to improve consistently and readability.

**Good**

```ruby
describe "Fight Club" do
  it "should have a first rule" do
    expect fight_club.rules[0] to eq "You do not talk about Fight Club."
  end

  context "when a fighter yells stop" do
    before :each do
      fight_club.fighters[0].yell "Stop"
    end

    it "should stop the fight"
      expect fight_club.current_fight.status to eq :over
    end
  end
end
```

### Avoid deep nesting and sibling root `describe` blocks.

**Bad**

```ruby
# jack_and_jill.rb
describe "Jack" do
  describe "as Jack's" do
    describe "medulla" do
      context "with an oblongata" do
        it "should regulate heart rate" do
           # ...
        end
      end
    end
  end
end

describe "Jill" do
  # ...
end
```

**Good**

```ruby
# jack.rb
describe "Jack's medulla" do
  context "with an oblongata" do
    it "should regulate heart rate" do
       # ...
    end
  end
end

# jill.rb
describe "Jill's" do
  # ...
end
```

### Avoid large spec files

If your spec file is over 500 lines, consider using a shared context to break it up.

### Set variables with `let`; use `let!` for immediate instantiation

**Bad**

```ruby
describe "Fight Club" do
  before :each do
    @first_rule = Rule.new
  end
end
```

**Good**

```ruby
describe "Fight Club" do
  let(:first_rule) { Rule.new }
end
```

### One `expect` per test

**Bad**

```ruby
it "should declare the rules of Fight Club" do
  expect(first_rule).to eq "You do not talk about Fight Club."
  expect(second_rule).to eq "You do NOT talk about Fight Club."
end
```

**Good**

```ruby
describe "the narrator" do
  it "should declare the first rule" do
    expect(first_rule).to eq "You do not talk about Fight Club."
  end

  it "should declare the second rule" do
    expect(second_rule).to eq "You do NOT talk about Fight Club."
  end
end
```

### Use appropriate matchers

```ruby
it "should declare the first rule" do
  expect(first_rule == "You do not talk about Fight Club.").to eq true # bad
  expect(first_rule).to include "Fight Club" # bad
  expect(first_rule).to eq "You do not talk about Fight Club." # good
end
```