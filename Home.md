Welcome to the JAVA-SERIAL wiki!
这是一个功能展示项目
数据库的设计是耦合度比较高的,也算是比较失败.
软件使用的时候,必须先连接自己的数据库(mysql),数据库的相关信息由用户自己定义.但是其结构是不能改变的.数据库名叫做ZB  其中有两张表是不能改变的.  连接数据库后,打开点击串口助手,会不停地读取数据并且存储到数据库.具体的结构是串口发送的数据必须是
              [数字][数字],[数字][数字]              当然这个也是可以自己在代码中更改的

代码可以自己更改.也可以解耦.具体的大家可以自己解决.如果有什么值得探讨的,请联系我吧qkmc@outlook.com
本人学生党一枚,代码粗浅,如有不喜,请大家轻喷之.


具体的数据库创建方法可使用下面这段sql代码:

/*
Navicat MySQL Data Transfer

Source Server         : remote
Source Server Version : 50717
Source Host           : 119.29.62.79:3306
Source Database       : zb

Target Server Type    : MYSQL
Target Server Version : 50717
File Encoding         : 65001

Date: 2017-03-02 18:26:33
*/

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for ishit
-- ----------------------------
DROP TABLE IF EXISTS `ishit`;
CREATE TABLE `ishit` (
  `isHit` int(2) NOT NULL,
  `date_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for tempandhum
-- ----------------------------
DROP TABLE IF EXISTS `tempandhum`;
CREATE TABLE `tempandhum` (
  `data_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `temp` double(12,0) DEFAULT NULL,
  `hum` double(12,0) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- ----------------------------
-- Table structure for test
-- ----------------------------
DROP TABLE IF EXISTS `test`;
CREATE TABLE `test` (
  `ids` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- ----------------------------
-- Table structure for zigbeesensor
-- ----------------------------
DROP TABLE IF EXISTS `zigbeesensor`;
CREATE TABLE `zigbeesensor` (
  `temperature` int(11) DEFAULT NULL,
  `wet` int(11) DEFAULT NULL,
  `time` char(14) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
