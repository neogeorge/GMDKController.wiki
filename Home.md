#region GMDK

        public ActionResult GMDK(EightTextModels model)
        {
            this.GetSexList();
            this.GetYearList();
            this.GetMonthList();
            this.GetDayList(null, null);
            this.GetHourList();
            this.GetMinuteList();
            this.GetYinYangList();
            this.GetBureauNumberList();
            return View(model);
        }

        [HttpPost]
        public ActionResult GMDK(EightTextModels model, int? page = 1)
        {
            Get24Days(ref model);

            #region Get Eight Text

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = GetYearT(tStr);
            model.LabelE2 = GetYearD(num.ToString());
            model.LabelE4 = GetMonthD(model);
            model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);

            if (model.LabelE4 == "丑" || (model.ddlMonth == "01" && model.LabelE4 == "子"))
            {
                int iS2 = iS - 1;
                tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
                num = iS2 % 12;

                model.LabelE1 = GetYearT(tStr);
                model.LabelE2 = GetYearD(num.ToString());
                model.LabelE3 = GetMonthT(model.LabelE1, model.LabelE4);
            }

            string tDayStr = string.Empty, dDayStr = string.Empty, tenGodStr = string.Empty;
            GetDay(iS.ToString(), model.ddlMonth, model.ddlDay, ref tDayStr, ref dDayStr);
            model.LabelE5 = tDayStr;
            model.LabelE6 = dDayStr;
            model.LabelE8 = GetTimeD(iS.ToString(), model.ddlMonth, model.ddlDay, model.ddlHour, model.ddlMinute);
            model.LabelE7 = GetTimeT(model.LabelE5, model.LabelE8);

            #endregion

            #region Get
            GetTenDaysFuFirst(ref model, "H");
            GetDPlate(ref model);
            GetTPlate(ref model);
            #endregion

            model.CustData = "國曆 " + model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay + "/" + " " + model.LabelE8 + "時";
            ViewBag.message2 = @"<script type='text/javascript' language='javascript'>$('#divPanel1').hide();$('#divPanel2').show();</script>";

            return GMDK(model);
        }

        #endregion


 #region Get Ten days & FuFirst

        /// <summary>
        /// 取得奇遁 旬&符首
        /// </summary>
        /// <param name="model"></param>
        /// <param name="mode"></param>
        private void GetTenDaysFuFirst(ref EightTextModels model, string mode)
        {
            string tdStr = string.Empty;
            switch(mode)
            {
                case "Y":
                    tdStr = model.LabelE1 + model.LabelE2;
                    break;
                case "M":
                    tdStr = model.LabelE3 + model.LabelE4;
                    break;
                case "D":
                    tdStr = model.LabelE5 + model.LabelE6;
                    break;
                case "H":
                    tdStr = model.LabelE7 + model.LabelE8;
                    break;
            }

            if (tdStr == "甲子" || tdStr == "乙丑" || tdStr == "丙寅" || tdStr == "丁卯" || tdStr == "戊辰" || 
                tdStr == "己巳" || tdStr == "庚午" || tdStr == "辛未" || tdStr == "壬申" || tdStr == "癸酉")
            {
                model.LabelTenDay = "子";
                model.LabelFuFirst = "戊";
            }
            else if (tdStr == "甲戌" || tdStr == "乙亥" || tdStr == "丙子" || tdStr == "丁丑" || tdStr == "戊寅" ||
                tdStr == "己卯" || tdStr == "庚辰" || tdStr == "辛巳" || tdStr == "壬午" || tdStr == "癸未")
            {
                model.LabelTenDay = "戌";
                model.LabelFuFirst = "己";
            }
            else if (tdStr == "甲申" || tdStr == "乙酉" || tdStr == "丙戌" || tdStr == "丁亥" || tdStr == "戊子" ||
                tdStr == "己丑" || tdStr == "庚寅" || tdStr == "辛卯" || tdStr == "壬辰" || tdStr == "癸巳")
            {
                model.LabelTenDay = "申";
                model.LabelFuFirst = "庚";
            }
            else if (tdStr == "甲午" || tdStr == "乙未" || tdStr == "丙申" || tdStr == "丁酉" || tdStr == "戊戌" ||
                tdStr == "己亥" || tdStr == "庚子" || tdStr == "辛丑" || tdStr == "壬寅" || tdStr == "癸卯")
            {
                model.LabelTenDay = "午";
                model.LabelFuFirst = "辛";
            }
            else if (tdStr == "甲辰" || tdStr == "乙巳" || tdStr == "丙午" || tdStr == "丁未" || tdStr == "戊申" ||
                tdStr == "己酉" || tdStr == "庚戌" || tdStr == "辛亥" || tdStr == "壬子" || tdStr == "癸丑")
            {
                model.LabelTenDay = "辰";
                model.LabelFuFirst = "壬";
            }
            else if (tdStr == "甲寅" || tdStr == "乙卯" || tdStr == "丙辰" || tdStr == "丁巳" || tdStr == "戊午" ||
                tdStr == "己未" || tdStr == "庚申" || tdStr == "辛酉" || tdStr == "壬戌" || tdStr == "癸亥")
            {
                model.LabelTenDay = "寅";
                model.LabelFuFirst = "癸";
            }
        }

        #endregion

        #region Get DPlate & TPlate

        /// <summary>
        /// 取得奇遁地盤天干
        /// </summary>
        /// <param name="model"></param>
        private void GetDPlate(ref EightTextModels model)
        {
            int iBureauNumber = int.Parse(model.ddlBureauNumber);
            int iFuFirst = GetTNum("戊");

            for (int i = 1; i <= 9; i++)
            {
                if (iBureauNumber == 1)
                    model.LabelDPlate1 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 2)
                    model.LabelDPlate2 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 3)
                    model.LabelDPlate3 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 4)
                    model.LabelDPlate4 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 5)
                    model.LabelDPlate5 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 6)
                    model.LabelDPlate6 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 7)
                    model.LabelDPlate7 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 8)
                    model.LabelDPlate8 = GetT(iFuFirst.ToString());
                else if (iBureauNumber == 9)
                    model.LabelDPlate9 = GetT(iFuFirst.ToString());

                if (model.ddlYinYang == "1")
                {
                    if (iBureauNumber == 9)
                        iBureauNumber = 1;
                    else
                        iBureauNumber++;
                }
                else
                {
                    if (iBureauNumber == 1)
                        iBureauNumber = 9;
                    else
                        iBureauNumber--;
                }

                if (iFuFirst == 10)
                    iFuFirst = 4;
                else if(iFuFirst == 4)
                    iFuFirst = 3;
                else if (iFuFirst == 3)
                    iFuFirst = 2;
                else if (iFuFirst == 2)
                    iFuFirst = 5;
                else
                    iFuFirst++;
            }

            model.LabelDPlate2 += model.LabelDPlate5;
        }

        /// <summary>
        /// 取得奇遁天盤天干
        /// </summary>
        /// <param name="model"></param>
        private void GetTPlate(ref EightTextModels model)
        {
            string tRadomStr = string.Empty, tRadomStr2 = string.Empty;

            //HourT
            if (model.LabelE7 == model.LabelDPlate1)
                tRadomStr = "1,8,3,4,9,2,7,6";
            else if (model.LabelE7 == model.LabelDPlate2)
                tRadomStr = "2,7,6,1,8,3,4,9";
            else if (model.LabelE7 == model.LabelDPlate3)
                tRadomStr = "3,4,9,2,7,6,1,8";
            else if (model.LabelE7 == model.LabelDPlate4)
                tRadomStr = "4,9,2,7,6,1,8,3";
            else if (model.LabelE7 == model.LabelDPlate6)
                tRadomStr = "6,1,8,3,4,9,2,7";
            else if (model.LabelE7 == model.LabelDPlate7)
                tRadomStr = "7,6,1,8,3,4,9,2";
            else if (model.LabelE7 == model.LabelDPlate8)
                tRadomStr = "8,3,4,9,2,7,6,1";
            else if (model.LabelE7 == model.LabelDPlate9)
                tRadomStr = "9,2,7,6,1,8,3,4";

            //T
            if (model.LabelFuFirst == model.LabelDPlate1)
                tRadomStr2 = "1,8,3,4,9,2,7,6";
            else if (model.LabelFuFirst == model.LabelDPlate2)
                tRadomStr2= "2,7,6,1,8,3,4,9";
            else if (model.LabelFuFirst == model.LabelDPlate3)
                tRadomStr2 = "3,4,9,2,7,6,1,8";
            else if (model.LabelFuFirst == model.LabelDPlate4)
                tRadomStr2 = "4,9,2,7,6,1,8,3";
            else if (model.LabelFuFirst == model.LabelDPlate6)
                tRadomStr2 = "6,1,8,3,4,9,2,7";
            else if (model.LabelFuFirst == model.LabelDPlate7)
                tRadomStr2 = "7,6,1,8,3,4,9,2";
            else if (model.LabelFuFirst == model.LabelDPlate8)
                tRadomStr2 = "8,3,4,9,2,7,6,1";
            else if (model.LabelFuFirst == model.LabelDPlate9)
                tRadomStr2 = "9,2,7,6,1,8,3,4";

            string[] tRadomAry = tRadomStr.Split(',');

            foreach (var tRadom in tRadomAry)
            {
                string[] tRadomAry2 = tRadomStr2.Split(',');

                if (tRadom == "1")
                    model.LabelTPlate1 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "2")
                    model.LabelTPlate2 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "3")
                    model.LabelTPlate3 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "4")
                    model.LabelTPlate4 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "6")
                    model.LabelTPlate6 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "7")
                    model.LabelTPlate7 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "8")
                    model.LabelTPlate8 = GetTPlateText(tRadomAry2[0], model);
                else if (tRadom == "9")
                    model.LabelTPlate9 = GetTPlateText(tRadomAry2[0], model);

                if (tRadomStr2.Length > 1)
                    tRadomStr2 = tRadomStr2.Substring(2, tRadomStr2.Length - 2);
            }

            string d2Str = model.LabelDPlate2.Substring(0, 1);
            string d2Str2 = model.LabelDPlate2.Substring(1, 1);

            if (d2Str == model.LabelTPlate1)
                model.LabelTPlate1 += d2Str2;
            else if (d2Str == model.LabelTPlate2)
                model.LabelTPlate2 += d2Str2;
            else if (d2Str == model.LabelTPlate3)
                model.LabelTPlate3 += d2Str2;
            else if (d2Str == model.LabelTPlate4)
                model.LabelTPlate4 += d2Str2;
            else if (d2Str == model.LabelTPlate5)
                model.LabelTPlate5 += d2Str2;
            else if (d2Str == model.LabelTPlate6)
                model.LabelTPlate6 += d2Str2;
            else if (d2Str == model.LabelTPlate7)
                model.LabelTPlate7 += d2Str2;
            else if (d2Str == model.LabelTPlate8)
                model.LabelTPlate8 += d2Str2;
            else if (d2Str == model.LabelTPlate9)
                model.LabelTPlate9 += d2Str2;
        }

        /// <summary>
        /// 取得奇遁天盤天干文字
        /// </summary>
        /// <param name="tRadom"佈盤順序></param>
        /// <param name="model"></param>
        /// <returns></returns>
        private string GetTPlateText(string tRadom, EightTextModels model)
        {
            string result = string.Empty;

            if (tRadom == "1")
                result = model.LabelDPlate1;
            else if (tRadom == "2")
                result = model.LabelDPlate2;
            else if (tRadom == "3")
                result = model.LabelDPlate3;
            else if (tRadom == "4")
                result = model.LabelDPlate4;
            else if (tRadom == "6")
                result = model.LabelDPlate6;
            else if (tRadom == "7")
                result = model.LabelDPlate7;
            else if (tRadom == "8")
                result = model.LabelDPlate8;
            else if (tRadom == "9")
                result = model.LabelDPlate9;

            return result;
        }

        /// <summary>
        /// 取得奇遁八門
        /// </summary>
        /// <param name="model"></param>
        private void GetEightDoor(ref EightTextModels model)
        {
            string tRadomStr = string.Empty;

            //T
            if (model.LabelFuFirst == model.LabelDPlate1)
                tRadomStr = "1,8,3,4,9,2,7,6";
            else if (model.LabelFuFirst == model.LabelDPlate2)
                tRadomStr = "2,7,6,1,8,3,4,9";
            else if (model.LabelFuFirst == model.LabelDPlate3)
                tRadomStr = "3,4,9,2,7,6,1,8";
            else if (model.LabelFuFirst == model.LabelDPlate4)
                tRadomStr = "4,9,2,7,6,1,8,3";
            else if (model.LabelFuFirst == model.LabelDPlate6)
                tRadomStr = "6,1,8,3,4,9,2,7";
            else if (model.LabelFuFirst == model.LabelDPlate7)
                tRadomStr = "7,6,1,8,3,4,9,2";
            else if (model.LabelFuFirst == model.LabelDPlate8)
                tRadomStr = "8,3,4,9,2,7,6,1";
            else if (model.LabelFuFirst == model.LabelDPlate9)
                tRadomStr = "9,2,7,6,1,8,3,4";
        }

        /// <summary>
        /// 取得奇遁八門文字
        /// </summary>
        /// <param name="num">八門宮數</param>
        /// <returns></returns>
        private string GetEightDoorText(int num)
        {
            string result = string.Empty;

            switch(num)
            {
                case 1:
                    result = "休";
                    break;
                case 2:
                    result = "死";
                    break;
                case 3:
                    result = "傷";
                    break;
                case 4:
                    result = "杜";
                    break;
                case 5:
                    result = "中<br/>宮";
                    break;
                case 6:
                    result = "開";
                    break;
                case 7:
                    result = "驚";
                    break;
                case 8:
                    result = "生";
                    break;
            }

            return result;
        }

        #endregion