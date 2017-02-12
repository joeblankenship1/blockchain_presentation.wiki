#IPFS demo commands

## Initialize the IPFS instance (data stored in .ipfs directory)

    ipfs init

## look at help hash and quick-start

    ipfs cat /ipfs/QmYwAPJzv5CZsnA625s3Xf2nemtYgPpHdWEz79ojWnPbdG/readme
    
    ipfs cat /ipfs/QmYwAPJzv5CZsnA625s3Xf2nemtYgPpHdWEz79ojWnPbdG/quick-start

## add files to your IPFS instance
    ipfs add -r .
    
        added QmbhSnwpTeT5bxDgTRMABy289ZWvfaJd9KzNxYYUTVpvg5 test/intro-bg.jpg
        added QmbhSnwpTeT5bxDgTRMABy289ZWvfaJd9KzNxYYUTVpvg5 test/subdir/intro-bg.jpg
        added QmYoVQBDELowhx1YZgwiSzEPZZuRUwqDEf6i7GFZxc84Rh test/subdir
        added QmQzt4782abhpDNTBmfhwE8jbVnjFV7HYEAb4hJyoe9roA test

## list contents of a dag node

    ipfs ls QmQzt4782abhpDNTBmfhwE8jbVnjFV7HYEAb4hJyoe9roA

## output hash content into file

    ipfs cat QmbhSnwpTeT5bxDgTRMABy289ZWvfaJd9KzNxYYUTVpvg5 > intro-bg2.jpg
    
    diff intro-bg.jpg intro-bg2.jpg

## start up an API and Gateway for your IPFS instance

    ipfs daemon

## look at our information

    ipfs id

## see our connections

    ipfs swarm peers

## inspect other node

    ipfs id QmY3xH9PWc4NpmupJ9KWE4r1w9XshvW6oGVeHAApuvVU2K

## view our image on localhost via browser

    localhost:8080/ipfs/QmbhSnwpTeT5bxDgTRMABy289ZWvfaJd9KzNxYYUTVpvg5

## view our image as dag node on the network

    gateway.ipfs.io/ipfs/QmbhSnwpTeT5bxDgTRMABy289ZWvfaJd9KzNxYYUTVpvg5

## view our directory as dag node on the network

    gateway.ipfs.io/ipfs/gateway.ipfs.io/ipfs/QmQzt4782abhpDNTBmfhwE8jbVnjFV7HYEAb4hJyoe9roA

## mount ipfs locally (need to install FUSE)

    ipfs mount

## open up webUI

    http://localhost:5001/webui

## Build a website on IPFS

    ipfs add -r site/
    
        added QmXvByP3hqxPHPNy1NujinRkKTeHa8KDwuag78uG7ktcMc site/index.html
        added QmfGLJ3mryLvicQqzdsghq4QRhptKJtBAPe7yDJxsBGSuy site/style.css
        added QmRYdurKXx57dSK79GK41ppR4XhDq8QTSCYU9SwQa37QNN site

    # take hash for site directory and put in https://gateway.ipfs.io/ipfs/QmRYdurKXx57dSK79GK41ppR4XhDq8QTSCYU9SwQa37QNN

    # publish to IPNS using site hash

    ipfs name publish QmRYdurKXx57dSK79GK41ppR4XhDq8QTSCYU9SwQa37QNN
    ipfs name resolve QmYTHguFHpqan2wcrk7vGmWhkDj8F3tAFjtj9zNzUy68AV/

    # view site at https://gateway.ipfs.io/ipns/QmYTHguFHpqan2wcrk7vGmWhkDj8F3tAFjtj9zNzUy68AV/

