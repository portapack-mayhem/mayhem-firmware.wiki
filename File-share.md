<h1>File Share</h1>
<p>A Sub-GHz file transfer app for PortaPack and Flipper Zero. It uses Flipper Share’s packet format, so File Share can exchange files with Flipper Share and with another PortaPack running File Share.</p>
<h2>Screen</h2>
<ul>
<li><strong>Frequency:</strong> Fixed at 433.92 MHz. The sending and receiving devices must use the same frequency.</li>
<li><strong>RF Amp / LNA / VGA:</strong> Receive settings. Initial values are RF Amp off, LNA 8, and VGA 10.</li>
<li><strong>TX settings:</strong> Transmit gain and RF amplifier controls.</li>
<li><strong>Send file:</strong> Opens the file picker. After you select a file, the app hashes it and starts sending.</li>
<li><strong>Receive:</strong> Listens for an incoming file. Press <strong>Stop RX</strong> to stop receiving.</li>
<li><strong>Transfer progress:</strong> Shows send or receive progress.</li>
<li><strong>Status and file name:</strong> Show the current operation and the file being transferred.</li>
</ul>
<h2>Receiving files</h2>
<p>When the app receives a file announcement, it requests the file’s data in groups of up to 16 blocks. It can request missing data again. Once all blocks arrive, it checks the file’s MD5 hash.</p>
<p>Verified files are saved in <code>/INBOX</code> on the SD card. The app adds a short transfer ID to the filename to avoid overwriting an existing file. For example, <code>photo_C7.jpg</code> is still a JPEG. While receiving, the app uses a temporary <code>.PART</code> file; stopping an incomplete transfer removes it.</p>
<h2>Radio format</h2>

Item | Format
-- | --
Frequency | 433.92 MHz
Packet size | 60 bytes
File data | Up to 52 bytes per data block
Integrity checks | CRC-8 per packet; MD5 for the completed file


<p>The transfer protocol sends a file announcement, handles requests for data blocks, and transfers the file in small packets.</p>
<h2>Limitations and tips</h2>
<ul>
<li>Both devices must be on 433.92 MHz and support the Flipper Share or File Share protocol.</li>
<li>Transfers can take a long time because files are sent in small blocks over Sub-GHz radio.</li>
<li>Received filenames are limited to 36 characters; unsupported characters are replaced with underscores.</li>
<li>Keep RX gain low when devices are close together. Increase it for greater distances if reception is poor.</li>
<li>Use only frequencies and transmit settings permitted by your local radio regulations.</li>
</ul>
