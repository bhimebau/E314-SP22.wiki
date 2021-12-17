# Lab 6: Flash Commands

In this lab, you will be creating commands to read and write sensor data to the flash memory on the STM32. 

## 1.0) Resources

* [Master STM32](https://leanpub.com/mastering-stm32): You should read
  chapter 20 (Memory) and chapter 21 (Flash). 


## 2.0) Flash Data Record Potential Formats

The following is an example of a possible flash record structure. You are free to create a different design for these structures for sensor data, log data, and raw data. 

```c
typedef struct sensordata {
  uint8_t watermark;               // 0x01=populated, 0xFF=unpopulated 
  uint8_t status;                  // record type, 01=sensor data, 02=log data;
  uint16_t record_number;          // Which number is this particular record 
  uint32_t timestamp;              // Time, bit packed into 32 bits
  uint16_t battery_voltage;        // 16 bit battery voltage
  int16_t temperature;             // STM32 Temperature sensor reading 
  uint32_t sensor_period;          // Reading from the light sensor
} sensordata_t;

typedef struct log_data {
  uint8_t watermark;               // 0x01=populated, 0xFF=unpopulated 
  uint8_t status;                  // record type, 01=sensor data, 02=log data;
  uint16_t record_number;          // Which number is this particular record 
  uint32_t timestamp;              // Time, bit packed into 32 bits
  uint8_t msg[8];                  // String message to make the record seem less cryptic.
} logdata_t;

typedef struct raw {               // Raw structure used to write sensordata and log_data to the flash 
  uint64_t data0;
  uint64_t data1;
} raw_t;
```

## 3.0) Sample Command

Create a command that samples the battery voltage, temperature, and
the period of the signal from the light sensor. This command will
write the sensor data along with the date and time to the flash. The
date should include month, day, and year. The time should include hour
(24-hour time, minute, and second.

While the data will be stored in the flash, it will not be immediately
visible from the command. You would need to run the **data** command
to see all of the data written to the flash.

The following is an example where this command is called. In this
example the command prompt includes the date and time. Your prompt may
not necessarily include this information.

```bash
02/20/2020 10:05:55 IULS> sample
OK
```

You should design the core of your command as a single function that
you can call when it is time to take data. The sample command should
just call this function. In the normal operation of the sensor, the
RTC alarm will be used to determine when it is time to run this
function rather than a command. The command is really just used to
test the function.

## 4.0) Log Function

Create a function that writes an entry into the flash as a log
message. To diagnose field issues, a time-stamped log entry can be
very helpful to determine when events have occurred. Note that this is
a function rather than a command.

Your code will call this function to note significant event. For
example, it might be helpful to call the function every time that the
code starts. This would allow it to be possible to determine when each
reset of the system occurs. This will be an important field
diagnostic.

## 5.0) Log Command

Create a command that allows the log data to be recovered from the
system. The data and log records can be mixed when they are stored in
the flash. However, this command will print only the log records. The
following is an example call of the log command.

```bash
01/14/2020 14:29:30 IULS> log
L,2,01/14/2020,14:29:30,r-cold
OK
01/14/2020 14:29:36 IULS>
```

Notice that the information has the following format: 

* D: Indicates that this is a log record. If this were a data record, a "D" would be indicated in this field. 
* Number: indicates the sequence number of this record.
* Date: pulled from the rtc when this sample was collected
* Time: pulled from the rtc when this sample was collected
* 8 character (max) string that indicates the nature of the event. 

## 6.0) Data Command 

To recover the saved data from the sensor, you will create a new
command that prints the saved sensor data in the system. The following is an
example output from the system with two data samples included.

```bash
02/20/2020 10:11:38 IULS> data
D,0,02/20/2020,10:11:33,2.978,24, 8.000
D,1,02/20/2020,10:11:38,2.978,23, 8.000
OK
02/20/2020 10:11:39 IULS>
```

Noticed that the data is organized into fields that include the following: 

* D: Indicates that this is a data record. If this were a log record, an "L" would be indicated in this field. 
* Number: indicates the sequence number of this record.
* Date: pulled from the rtc when this sample was collected
* Time: pulled from the rtc when this sample was collected
* Battery Voltage
* Temperature Celcius
* Light Sensor Period: measured in clock ticks. Lower numbers represent higher frequencies (more light hitting sensor). 

## 7.0) Flash Erase Command

WHen you download your program to the STM32 using gdb/openocd. Openocd
only erases the flash pages that are minimally necessary to hold the
new program. This means that the upper portion of the flash memory
where you are storing data/log records will not get erased. You will
want to create a command that erases the pages where you are storing records. The following example functions are provided as a reference design: 

```c
extern int _edata;
extern int _sdata;
extern int __fini_array_end;

int flash_erase(void) {
  uint32_t FirstPage = 0, NbOfPages = 0, BankNumber = 0;
  uint32_t PAGEError = 0;
  /* __IO uint32_t data32 = 0 , MemoryProgramStatus = 0; */

  static FLASH_EraseInitTypeDef EraseInitStruct;
  uint32_t program_end = ((uint32_t )&__fini_array_end 
                  + (uint32_t)&_edata
                  - (uint32_t)&_sdata); 
  uint32_t bottom  = (((uint32_t)program_end & ~0x7FF) + 0x800);
  uint32_t top = FLASH_END;
  
  HAL_FLASH_Unlock();
  /* Clear OPTVERR bit set on virgin samples */
  __HAL_FLASH_CLEAR_FLAG(FLASH_FLAG_OPTVERR); 
  /* Get the 1st page to erase */
  FirstPage = GetPage(bottom);
  /* Get the number of pages to erase from 1st page */
  NbOfPages = GetPage(top) - FirstPage + 1;
  /* Get the bank */
  BankNumber = GetBank(bottom);
  /* Fill EraseInit structure*/
  EraseInitStruct.TypeErase   = FLASH_TYPEERASE_PAGES;
  EraseInitStruct.Banks       = BankNumber;
  EraseInitStruct.Page        = FirstPage;
  EraseInitStruct.NbPages     = NbOfPages;

  /* Note: If an erase operation in Flash memory also concerns data in the data or instruction cache,
     you have to make sure that these data are rewritten before they are accessed during code
     execution. If this cannot be done safely, it is recommended to flush the caches by setting the
     DCRST and ICRST bits in the FLASH_CR register. */
  if (HAL_FLASHEx_Erase(&EraseInitStruct, &PAGEError) != HAL_OK) {
    HAL_FLASH_Lock();
    return (-1);
  }
  HAL_FLASH_Lock();
  return(0);
} 

static uint32_t GetPage(uint32_t Addr) {
  uint32_t page = 0;
  
  if (Addr < (FLASH_BASE + FLASH_BANK_SIZE))
  {
    /* Bank 1 */
    page = (Addr - FLASH_BASE) / FLASH_PAGE_SIZE;
  }
  else
  {
    /* Bank 2 */
    page = (Addr - (FLASH_BASE + FLASH_BANK_SIZE)) / FLASH_PAGE_SIZE;
  }
  
  return page;
}

static uint32_t GetBank(uint32_t Addr) {
  return FLASH_BANK_1;
}
```

You should create a command that will erase all of the data and log
entries. The command will be called **ef** for erase flash. The
following is an example call:

```bash
01/14/2020 14:29:36 IULS> ef,all
OK
01/14/2020 14:42:12 IULS> 
```

### 8.0) What to turn in

You should commit your code to your repository and submit the link to
the repository commit. You should be prepared to demonstrate your
system's functionality in class.  This assignment is worth 100 points.

