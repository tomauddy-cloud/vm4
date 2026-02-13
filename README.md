# vm4
10/2/69 14.25
/******************** CONFIG ********************/
const SPREADSHEET_ID = '1yF2jIPcKXgGLDQFcsDABY-zQeoj87XquGaENwTgN8xQ';
const ROOT_FOLDER_NAME = 'AnimalSurvey_OwnerPhotos';

/******************** MAIN ********************/
function doPost(e) {
  try {

    if (!e || !e.postData || !e.postData.contents) {
      return output_('No POST data received');
    }

    const data = JSON.parse(e.postData.contents || "{}");
    const ss = SpreadsheetApp.openById(SPREADSHEET_ID);
    const timestamp = new Date();

    const year = safe_(data.year) || '2569';
    const centerName = safe_(data.centerName || data.center);
    const communityName = safe_(data.communityName || data.community);

    if (!centerName || !communityName) {
      return output_('กรุณาระบุชื่อศูนย์บริการและชุมชน');
    }

    const addr = data.address || {};
    const pets = Array.isArray(data.pets) ? data.pets : [];

    const centerSheet = getOrCreateSheet_(ss, centerName);
    const communitySheet = getOrCreateSheet_(ss, communityName);

    /*************** DRIVE STRUCTURE ***************/
    const rootFolder = getOrCreateFolder_(null, ROOT_FOLDER_NAME);
    const yearFolder = getOrCreateFolder_(rootFolder, year);
    const centerFolder = getOrCreateFolder_(yearFolder, cleanName_(centerName));
    const communityFolder = getOrCreateFolder_(centerFolder, cleanName_(communityName));

    /*************** OWNER FOLDER NAME (พร้อมที่อยู่) ***************/
    const ownerNameClean = cleanName_(safe_(data.ownerName));

    const houseNo = safe_(addr.addrNo);
    const road = safe_(addr.road);

    let ownerFolderName = 'เจ้าของ_' + ownerNameClean;

    if (houseNo) ownerFolderName += ' บ้านเลขที่' + houseNo;
    if (road) ownerFolderName += ' ถนน' + road;

    ownerFolderName = ownerFolderName.replace(/[\\/:*?"<>|]/g, '');

    const ownerFolder = getOrCreateFolder_(communityFolder, ownerFolderName);

    /*************** SAVE OWNER PHOTO ***************/
    const ownerPhotoUrl =
      savePhotoSmart_(
        data.ownerPhotoBase64 || data.ownerPhoto || data.ownerImage,
        ownerFolder,
        'รูปเจ้าของ'
      );

    const petMainFolder =
      getOrCreateFolder_(ownerFolder,
        'สัตว์เลี้ยงของ_' + ownerNameClean);

    /*************** NO PET CASE ***************/
    if (pets.length === 0) {

      const rowObj = buildRowObject_(timestamp, year, centerName, communityName,
                                     data, {}, addr, ownerPhotoUrl, '');

      appendByHeader_(centerSheet, rowObj);
      appendByHeader_(communitySheet, rowObj);
      return output_('success', true);
    }

    /*************** LOOP PETS ***************/
    pets.forEach((pet, index) => {

      let petPhotoUrl = '';

      const petPhotoData =
        pet.petPhotoBase64 || pet.photoBase64 ||
        pet.image || pet.photo || '';

      if (petPhotoData) {
        petPhotoUrl =
          savePhotoSmart_(
            petPhotoData,
            petMainFolder,
            'สัตว์ลำดับ' + (pet.no || index + 1)
          );
      }

      const rowObj = buildRowObject_(timestamp, year, centerName, communityName,
                                     data, pet, addr, ownerPhotoUrl, petPhotoUrl);

      appendByHeader_(centerSheet, rowObj);
      appendByHeader_(communitySheet, rowObj);
    });

    return output_('success', true);

  } catch (err) {
    Logger.log(err);
    return output_(err.message);
  }
}

/******************** BUILD ROW OBJECT ********************/
function buildRowObject_(timestamp, year, centerName, communityName,
                         data, pet, addr, ownerPhotoUrl, petPhotoUrl) {

  pet = pet || {};

  const raisingType =
      safe_(pet.raisingType) ||
      safe_(data.raisingType) ||
      safe_(pet.careType) ||
      safe_(data.careType);

  const raisingLocation =
      safe_(pet.raisingLocation) ||
      safe_(data.raisingLocation);

  const raisingArea =
      safe_(pet.raisingArea) ||
      safe_(data.raisingArea);

  return {

    "timestamp": timestamp,
    "ปีงบประมาณ": year,
    "ศูนย์บริการ": centerName,
    "ชุมชน": communityName,

    "ประเภทสัตว์": safe_(data.animalType),
    "ชนิดสัตว์ (อื่น)": safe_(data.otherAnimalType),
    "จำนวนสัตว์ (อื่น)": safe_(data.otherAnimalQty),

    "ลำดับสัตว์": safe_(pet.no),
    "ชื่อสัตว์": safe_(pet.name),
    "เพศ": safe_(pet.gender),
    "อายุ (ปี)": safe_(pet.ageYear),
    "อายุ (เดือน)": safe_(pet.ageMonth),
    "สี / ตำหนิ": safe_(pet.color),

    "สถานะทำหมัน": safe_(pet.sterilization),
    "วันที่ฉีดยาคุม": safe_(pet.contraceptiveDate),
    "สัตวแพทย์ผู้ฉีดยาคุม": safe_(pet.contraceptiveVet),

    "สถานะวัคซีนพิษสุนัขบ้า": safe_(pet.rabiesStatus),
    "วันที่ฉีดวัคซีน": safe_(pet.rabiesDate),
    "สัตวแพทย์ผู้ฉีดวัคซีน": safe_(pet.rabiesVet),

    "ลักษณะการเลี้ยง": raisingType,
    "สถานที่เลี้ยง": raisingLocation,

    "ชื่อเจ้าของสัตว์": safe_(data.ownerName),
    "เลขบัตรประชาชน": safe_(data.citizenId),
    "เบอร์โทรศัพท์มือถือ": safe_(data.phone),
    "เบอร์โทรศัพท์บ้าน": safe_(data.homePhone),

    "บ้านเลขที่": safe_(addr.addrNo),
    "ถนน": safe_(addr.road),
    "ซอย": safe_(addr.soi),
    "ตำบล": safe_(addr.subdistrict),
    "อำเภอ": safe_(addr.district),
    "จังหวัด": safe_(addr.province),

    "ผู้บันทึก": safe_(data.recorderName),
    "ตำแหน่ง": safe_(data.recorderRole),

    "พื้นที่การเลี้ยง": raisingArea,

    "ลิงก์รูปโปรไฟล์เจ้าของสัตว์": ownerPhotoUrl || '',
    "ลิงก์รูปสัตว์เลี้ยง ช่องเลื่อน": petPhotoUrl || ''
  };
}

/******************** APPEND BY HEADER ********************/
function appendByHeader_(sheet, rowObj) {

  const headersMaster = Object.keys(rowObj);

  if (sheet.getLastRow() === 0) {
    sheet.appendRow(headersMaster);
  }

  const headers = sheet.getRange(1, 1, 1, sheet.getLastColumn())
                       .getValues()[0];

  const row = headers.map(h => rowObj[h] || '');

  sheet.appendRow(row);
}

/******************** HELPERS ********************/
function safe_(v){
  return (v === null || v === undefined) ? '' : v.toString().trim();
}

function getOrCreateSheet_(ss, name){
  let sheet = ss.getSheetByName(name);
  if (!sheet) sheet = ss.insertSheet(name);
  return sheet;
}

function getOrCreateFolder_(parent, name){

  name = (name || 'Unknown').toString().trim();

  if (!parent){
    const it = DriveApp.getFoldersByName(name);
    return it.hasNext() ? it.next() : DriveApp.createFolder(name);
  }

  const it = parent.getFoldersByName(name);
  return it.hasNext() ? it.next() : parent.createFolder(name);
}

function cleanName_(text){
  return (text || '')
    .toString()
    .trim()
    .replace(/\s+/g, '_')
    .replace(/[\\/:*?"<>|]/g, '');
}

function savePhotoSmart_(base64Data, folder, fileName){

  if (!base64Data || typeof base64Data !== 'string') return '';

  try{

    if (base64Data.indexOf('base64,') !== -1){
      base64Data = base64Data.split('base64,')[1];
    }

    const bytes = Utilities.base64Decode(base64Data);
    const blob = Utilities.newBlob(bytes, 'image/jpeg', fileName + '.jpg');
    const file = folder.createFile(blob);

    file.setSharing(
      DriveApp.Access.ANYONE_WITH_LINK,
      DriveApp.Permission.VIEW
    );

    return file.getUrl();

  } catch(err){
    Logger.log(err);
    return '';
  }
}

function output_(msg, ok){
  return ContentService
    .createTextOutput(JSON.stringify({
      status: ok ? 'success' : 'error',
      message: msg
    }))
    .setMimeType(ContentService.MimeType.JSON);
}
