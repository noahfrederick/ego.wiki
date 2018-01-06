Adds integration with [ledger](https://www.ledger-cli.org/), the double-entry accounting system, providing handlers for reporting on liabilities and expenses.

```ruby
# ~/.config/ego/plugins/ledger.rb
Ego.plugin do |robot|
  robot.can 'report how much money you owe/are owed'

  robot.on(/^how much(?: money)? (?:(?:do I owe|am I owed by) (?<who>\w+)|does (?<who>\w+) owe|do I owe|am I owed)/i) do |params|
    args = ['ledger', 'balance', '--permissive']

    if params[:who]
      args << "^Liabilities:.*#{params[:who]}"
    else
      args << "^Liabilities"
    end

    emote 'checks ledger'
    system(*args)
  end

  robot.can 'report on spending in a category and/or period of time'

  robot.on(/^how much(?: money)? did I spend( on (?<cat>\w+))?(?<period> ((this|last) (week|month|quarter|year)|today|yesterday))?/i) do |params|
    args = ['ledger', 'balance', '--permissive']

    if params[:period]
      args << '--period'
      args << params[:period]
    end

    if params[:cat]
      args << "^Expenses:.*#{params[:cat]}"
    else
      args << '^Expenses'
    end

    emote 'checks ledger'
    system(*args)
  end
end
```

### Example Usage

```
$ ego how much did I spend on food last month                                                                                                                                                                                      
*checks ledger*
             $105.11  Expenses:Food
              $28.47    Dining
              $76.64    Groceries
--------------------
             $105.11
```