Adds a `Robot#memory` method providing a simple, persistent key-value store along with handlers for adding, retrieving, and removing definitions.

The default memory store location is `~/.local/share/ego/default.yml`.

```ruby
# ~/.config/ego/plugins/memory.rb
Ego.plugin do |robot|
  robot.can 'learn new facts'

  robot.on(
    /^remember(?: that)?\s+(?<term>(?:a |an |the )?.+?) is (?<definition>.+)/i => 7,
    /^remember(?: that)?\s+(?<term>(?:the )?.+?) are (?<definition>.+)/i => 7,
    /^(?<term>(?:a |an |the )?.+?) is (?<definition>.+)/i => 2,
    /^(?<term>(?:the )?.+?) are (?<definition>.+)/i => 2,
  ) do |term, definition|
    memory.store(term, definition)
    say "Okay, I'll remember that about %s.", term
  end

  robot.can 'recall facts'

  robot.on(
    /^tell me about\s+(?<term>.+)/i => 5,
    /^(?<qword>what|who) (?<number>is|are)\s+(?<term>.+)/i => 5,
  ) do |term, number = 'is', qword = 'what'|
    definition = memory.retrieve(term)

    if definition
      say '%s %s %s.', term, number, definition
    else
      say "I don't know %s that is.", qword
    end
  end

  robot.can 'forget about facts'

  robot.on(
    /^forget(?: that| about)?\s+(?<term>(?:a |an |the )?.+)/i => 7,
    /^forget(?: that| what)\s+(?<term>(?:a |an |the )?.+)\s+(?:is|are)/i => 7,
  ) do |term|
    memory.destroy!(term)
    say "Okay, I already forgot about %s.", term
  end

  robot.on_ready do
    @memory_stores = {}
  end

  robot.on_shutdown do
    @memory_stores.each do |name, store|
      store.persist! if store.dirty?
    end
  end

  robot.on_status do
    if @memory_stores.empty?
      puts 'no memory stores loaded'
    end

    @memory_stores.each do |name, store|
      printf(
        "%s memory store loaded from %s (%i terms)\n",
        name,
        store.path,
        store.contents.count
      )
    end
  end

  robot.provide :memory do |name = :default|
    @memory_stores[name] ||= RobotStorage.new(name)
  end

  class RobotStorage
    attr_reader :contents

    def initialize(name)
      require 'yaml'

      @name = name
      @dirty = false
      @contents = read || {}
    end

    def path
      @path ||= Ego::Filesystem.data("#{@name}.yml")
    end

    def read
      YAML.load_file(path) if File.exist?(path)
    end

    def store(key, value)
      @dirty = true
      @contents[key] = value
    end

    def retrieve(key, default = nil)
      @contents[key] || default
    end

    def destroy!(key)
      @dirty = true
      @contents.delete(key)
    end

    def dirty?
      @dirty
    end

    def persist!
      unless File.exists?(path)
        require 'fileutils'
        FileUtils.mkdir_p(Ego::Filesystem.data)
      end

      File.open(path, 'w+') do |f|
        YAML.dump(@contents, f)
      end
    end
  end
end
```