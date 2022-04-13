1 运行传参
------

> Usage: dma-proxy-test <# of DMA transfers to perform> <# of bytes in each transfer in KB (< 1MB)> <optional verify, 0 or 1>

1.  argv\[1\] = DMA传输次数            → num\_transfers
2.  argv\[2\] = 每次传输数据量大小  → test\_size\*1024 (Bytes)
3.  argv\[3\] = 是否验证                      → verify

2 宏定义参数
-------

    #define TX_CHANNEL_COUNT 1
    #define RX_CHANNEL_COUNT 1
    
    const char *tx_channel_names[] = { "dma_proxy_tx", /* add unique channel names here */ };
    const char *rx_channel_names[] = { "dma_proxy_rx", /* add unique channel names here */ };

上述四个参数，需要与设备树中的设置相匹配！目前的设备树：

    /include/ "system-conf.dtsi"
    #include "zcu111.dtsi"
    / {
            dma_proxy {
              compatible ="xlnx,dma_proxy";
              dmas = <&axi_dma_0 0  &axi_dma_0 1>;
              dma-names = "dma_proxy_tx", "dma_proxy_rx";
              dma-coherent;
            } ;
    };

因为这里只定义了收发各一个通道，并命名数据通道为`"dma_proxy_tx", "dma_proxy_rx"`

P.S. 这里的`axi_dma_0`是dtb_generator根据PL的hdf文件生成的节点名，跟PL中放下的axi_dma的名字相关，具体看`pl.dtsi`生成的节点名！

3 走走main流程
----------

### 3.1 TX通道

#### 3.1.1 打开tx通道描述符

    tx_channels[i].fd = open("/dev/dma_proxy_tx", O_RDWR);

#### 3.1.2 将buffer映射到用户空间

    tx_channels[i].buf_ptr = (struct channel_buffer *)mmap(NULL, sizeof(struct channel_buffer) * TX_BUFFER_COUNT, PROT_READ | PROT_WRITE, MAP_SHARED, tx_channels[i].fd, 0);

### 3.2 RX通道

同TX通道

### 3.3 setup\_threads

在这个函数中，为每个DMA通道单独启动了一个线程，进行收发数据

为收发数据分别调用了`rx_thread` `tx_thread`

### 3.4 收发信号

#### 3.4.1 RX

    // 启动接收
    ioctl(channel_ptr->fd, START_XFER, &buffer_id);
    // 等待接收完成
    ioctl(channel_ptr->fd, FINISH_XFER, &buffer_id);
    // 接收到的数据
    unsigned int *buffer = &channel_ptr->buf_ptr[buffer_id].buffer;
    int i;
    for (i = 0; i < 1; i++) // test_size / sizeof(unsigned int); i++) this is slow
    	if (buffer[i] != i + rx_counter) {
    		printf("buffer not equal, index = %d, data = %d expected data = %d\n", i,
    			buffer[i], i + rx_counter);
    		break;
    	}

#### 3.4.2 TX

    // 准备数据
    unsigned int *buffer = (unsigned int *)&channel_ptr->buf_ptr[buffer_id].buffer;
    for (i = 0; i < test_size / sizeof(unsigned int); i++)
    	buffer[i] = i + ((TX_BUFFER_COUNT / BUFFER_INCREMENT) - 1) + counter;
    // 启动发送
    ioctl(channel_ptr->fd, START_XFER, &buffer_id);
    // 等待发送完成
    ioctl(channel_ptr->fd, FINISH_XFER, &buffer_id);