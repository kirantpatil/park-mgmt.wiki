Welcome to the park-mgmt wiki!

# How to Run

## Local way

    git clone https://github.com/acdesouza/rails-and-server-sent-events.git .
    bundle install
    bundle exec rake db:create db:migrate
    bundle exec rails s

## And then...

    On Browser: localhost:3000 (It will load the svg image)
    On Terminal: 
                 1. rails c  #Open rails console
                 2. Event.new(pdata: "010101")
                 2. e = Event.find(1)
                 3. e.pdata = "00000010000000000000000"  #(each bit is a position in the svg image, 1 will set to red and 0 will set to green) (the four slots number corresponds to 7, 21, 35 and 46)
                 4. e.save    #Add pdata value to database
    On Browser: Observe the the slots will change color to red or green 
    