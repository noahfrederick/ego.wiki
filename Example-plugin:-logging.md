Adds a `Robot#log` method and automatically logs any queries that Ego receives but can't understand.

The default log file is written to `~/.local/share/ego/ego.log`.

```ruby
# ~/.config/ego/plugins/logging.rb
Ego.plugin do |robot|
  robot.can 'write to a log file'

  robot.on_unhandled_query do |query|
    log.info 'Could not handle query: "%s"' % query
  end

  robot.on_ready do
    @loggers = {}
  end

  robot.on_status do
    if @loggers.empty?
      puts 'no logs active'
    end

    @loggers.each do |name, logger|
      printf(
        "%s log is active (%s)\n",
        name,
        logger.path
      )
    end
  end

  robot.provide :log do |name = :ego|
    @loggers[name] ||= RobotLogger.new(name)
    @loggers[name].logger
  end

  class RobotLogger
    attr_reader :logger

    def initialize(name)
      require 'logger'

      @name = name
      @logger = Logger.new(
        path,
        progname: 'Ego',
        datetime_format: '%Y-%m-%d %H:%M:%S',
        formatter: proc { |severity, datetime, progname, msg|
          "#{datetime}: #{severity} -- #{progname}: #{msg}\n"
        }
      )
    end

    def path
      @path ||= Ego::Filesystem.data("#{@name}.log")
    end
  end
end
```