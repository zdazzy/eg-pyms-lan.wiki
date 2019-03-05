Hello,

I Know this is a little late, and I am not shure if you still support this.
But I try to get the script running:

I am using a Mac with 10.14.3 and Python 2.7.10
Right now the script doesn't work, I tried this:


./pyms-socket.py 192.168.10.102 1 1:1
Traceback (most recent call last):
  File "./pyms-socket.py", line 32, in <module>
    dev.set_socket_states(states)
  File "//eg-pyms-lan-master/PyMS.py", line 50, in set_socket_states
    self.socket_states = self.__decode_socket_states(map(ord, self.__read_4_bytes()))
  File "/xxxxxxxxxxxxxxx/eg-pyms-lan-master/PyMS.py", line 92, in __decode_socket_states
    raise Exception('Invalid states')
Exception: Invalid states

The Ip is right, i am able to connect to the Webinterface.
I also tried to use a hostname instead of an IP (edited /etc/host)

What do i wrong? Is it because I use the newer version? EG-PMS2-LAN??

Best regards Nils 
