Adds a `Robot#http` method for making HTTP requests (using the `rest-client` gem).

```ruby
# ~/.config/ego/plugins/http.rb
Ego.plugin do |robot|
  robot.can 'make HTTP requests'

  # @overload robot.http
  #   Get the HTTP client
  #   @return [RestClient]
  # @overload robot.http(url)
  #   Get a new HTTP resource object
  #   @param url [String] URL of resource
  #   @return [RestClient::Resource]
  #
  # @example GET a resource
  #   response = robot.http.get('http://example.com')
  #
  # @example Create a new client and then perform the GET
  #   client = robot.http('http://example.com')
  #   response = client.get
  #
  robot.provide :http do |url = nil|
    begin
      require 'rest-client'
    rescue LoadError
      alert "I need 'rest-client' installed to be able to make HTTP requests."
      return
    end

    if url
      RestClient::Resource.new(url)
    else
      RestClient
    end
  end
end
```