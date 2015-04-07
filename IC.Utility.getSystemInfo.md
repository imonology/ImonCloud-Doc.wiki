
###IC.Utility.getSystemInfo();


功能說明
------------

  獲得系統資訊


getSystemInfo= function () {


	return {

		gid:		process.getgid ? process.getgid() : 'unknown',

		uid:		process.getuid ? process.getuid() : 'unknown',

		arch:		process.arch,

        osarch:     os.arch(),

		platform: 	process.platform,

        osplatform: os.platform(),

        ostype:     os.type(),

        osrelease:  os.release(),

		node_ver:	process.version,

		start_time: IC.Stat.startTime,

		uptime: 	process.uptime(),

		hostname:  	os.hostname(),

		mem_total: 	os.totalmem(),

		mem_free:  	os.freemem(),

		mem_proc:	IC.sys.inspect(process.memoryUsage()),

		net_in:		IC.Stat.get('net_in'),

		net_out:	IC.Stat.get('net_out'),

		conn_count: IC.Conn.getConnCount(),

		cpu_load:	os.loadavg(),

		cpus: 		os.cpus(),

		channels:	IC.Comm.list().length,

		subscribers: IC.Comm.count(),

        additional: realtimeInfo,

	};


}


變數說明
---------------
+ 傳入(input)
    
     無

+ 傳出(callback)

     無

+ 回傳(return)
    
	 + return {  } ; 

        變數類型: Data Object 

        變數說明: 一些系統資訊 。
