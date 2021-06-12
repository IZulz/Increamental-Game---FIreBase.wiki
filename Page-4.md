# 4. Technical Design

## 4.1	Class Diagram <br>
[Class Diagram](https://drive.google.com/file/d/1UCXlGgZG4fYSRQMWihj9MI3ePuqVHcQv/view?usp=sharing)

## 4.2	Activity Diagram <br>
[Activity Diagram](https://drive.google.com/file/d/11Td3PtmtRUWsS28OkcMm2CJAxtpEKF_c/view?usp=sharing)

# 5. Administrative Data
## 5.1	Server <br>

<table>
   <tr>
      <td>Item	</td>
      <td>Value	</td>
      <td>Note</td>
   </tr>
   <tr>
      <td>Host IP</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>Domain name	</td>
      <td>Firebase</td>
      <td></td>
   </tr>
   <tr>
      <td>Username</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>Password</td>
      <td></td>
      <td></td>
   </tr>
</table><br>

## 5.2	Database
<table>
   <tr>
      <td>Item	</td>
      <td>Value	</td>
      <td>Note</td>
   </tr>
   <tr>
      <td>Host IP</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>Domain name	</td>
      <td>Firebase</td>
      <td></td>
   </tr>
   <tr>
      <td>Server Username</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>Server Password</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>DB Username</td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td>DB Password</td>
      <td></td>
      <td></td>
   </tr>
</table>


# 6. Reusable Codes

## 6.1	Achiefment script
### 6.1.1 Description
Script ini di gunakan untuk membuat sebuah achiefment baru sesuai keinginan programmer
<br>

### 6.1.2 How to Use
Dengan menanmbah kan `UnlockAchievment(AchievmentType, string)` pada suatu fungsi saat fungsi itu di eksekusi atau saat suatu flow atau ketentuan tertentu ter capai. Jangan lupa menambah kan value dari class AchievmentData pada game editor. BIla ingin menambah type achievment baru bisa menambah kan nya pada AchievmentType

# 7. Other Notes
pada game ini juga terdapat scene awal dimana player dapat memilih untuk memuat data game baik dari penyimpanan internal maupun dari penyimpanan cloud
