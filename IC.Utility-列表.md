createUUID

createToken						// generate a random number and convert it to base 36 (0-9a-z):

createID						// generate a random number ID (internal use)

getTrimedByteStringByLength

clone

asyncCall 

safeCall

timeoutCall

getLocalIP

getLocalDomain

HTTPpost

HTTPget

convertJSON

convertString

emailText

userSettings

getDateTimeString

validatePath

dumpError

notifyAdmin

isPortOpen(port, onResponse)				// check whether a given port is still open

getSystemInfo()					// get a current snapshot of system's hardware

hash(data, type)				// generate a hash from data, given encryption type

localISOString(date, includeSeconds)	// convert a date to local ISO string

isBinary(str)			// test if a string is binary (non-printable characters)

getLocalPort(onDone, name)	// obtain a port from monitor for a local server

getEntryServer()	// get domain + port for current entry server

mixin()				// mix two objects into the same object

readJSON(path)			// read a JSON file as a js object

readFile(path, onDone)			// read & write files

writeFile(path, file, onDone)

readSystemConfig(onDone)		// read & write config.js for ImonCloud

writeSystemConfig(file, onDone)

