The Sneakers worker DSL was made to be remarkably similar to existing DSL such as Sidekiq or Resque, however where appropriate we deviated from the path dictated by those.


Here is an example of a worker which does simple scraping of Web page titles as they come.

```ruby
require 'sneakers'
require 'open-uri'
require 'nokogiri'


class TitleScraper
  include Sneakers::Worker
  from_queue 'downloads'

  def work(msg)
    doc = Nokogiri::HTML(open(msg))
    worker_trace "FOUND <#{doc.css('title').text}>"
    ack!
  end
end
```

### Quick overview
You should expect composition all over. This is why a sneaker worker is actually mixed in and not derived from. 

In more advanced scenarios you would be able to mix in *components* over a worker into your own worker class - but this may be too soon to discuss.

Declaring a queue is simply done with `from_queue`. What you won't see here is that Sneakers will be smart enough to namespace your environment to this. For example under the `development` environment your queue will really be `downloads_development` on RabbitMQ. You can always opt-out or opt-in to this, and it's detected automatically from your existing `RACK_ENV`.

#### Message
A work unit, or message, will be what ever you pushed to the queue.

#### Job control
You can signal back what you've decided to do about a specific work item. 
* ack! - signal back to RabbitMQ that this is really done. Take the item off the queue forever.
* nack! - signal back that this message yielded an unsuccessful job. RabbitMQ will take care of reinserting it back to the queue.
* reject! - special feedback that indicates the message should move to a different queue or dead-letter-box. This is reserved.
