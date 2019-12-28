
・プログラム書き込み時はJ2のTXをGNDにつなぐ

・V2.1ではRS232は使えない可能性[issues](https://github.com/doppelgrau/esp32-f9p-io-board/issues/18)
・24V入力ではK1リレーコイルを壊す。COM-NOを直結すれば動くが突入電流の危険あり
・AsyncUDP.cpp

void AsyncUDP::_recv(udp_pcb *upcb, pbuf *pb, const ip_addr_t *addr, uint16_t port, struct netif * netif)
{
    while(pb != NULL) {
        pbuf * this_pb = pb;
        pb = pb->next;
        this_pb->next = NULL;
        if(_handler) {
            AsyncUDPPacket packet(this, this_pb, addr, port, netif);
            _handler(packet);
        } else {	
            pbuf_free(this_pb);//https://github.com/espressif/arduino-esp32/issues/2685
        }

    }
}