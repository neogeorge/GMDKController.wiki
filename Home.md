using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using FL.Class;
using FL.Helper;

namespace FL.Fontend.Controllers
{
    public class GMDKController : Controller
    {
        #region Index

        public ActionResult Index(EightTextClass model)
        {
            this.GetSexList();
            this.GetYearList();
            this.GetMonthList();
            this.GetDayList(null, null);
            this.GetHourList();
            this.GetMinuteList();
            this.GetYinYangList();
            this.GetBureauNumberList();
            this.GetAskList();
            return View(model);
        }

        [HttpPost]
        public ActionResult Index(EightTextClass model, int? page = 1)
        {
            EightTextHelper.Get24Days(ref model);

            #region Get Eight Text

            int iS = int.Parse(model.ddlYear);
            string tStr = model.ddlYear.Substring(model.ddlYear.Length - 1, 1);
            string color24Str = string.Empty;
            int num = int.Parse(model.ddlYear) % 12;
            model.LabelE1 = EightTextHelper.GetYearT(tStr);
            model.LabelE2 = EightTextHelper.GetYearD(num.ToString());
            model.LabelE4 = EightTextHelper.GetMonthD(model, ref color24Str);
            ViewBag.message = string.Format(@"<script type='text/javascript' language='javascript'>Run24Color({0});</script>", color24Str);
            model.LabelE3 = EightTextHelper.GetMonthT(model.LabelE1, model.LabelE4);

            if (model.LabelE4 == "丑" || (model.ddlMonth == "01" && model.LabelE4 == "子"))
            {
                int iS2 = iS - 1;
                tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
                num = iS2 % 12;

                model.LabelE1 = EightTextHelper.GetYearT(tStr);
                model.LabelE2 = EightTextHelper.GetYearD(num.ToString());
                model.LabelE3 = EightTextHelper.GetMonthT(model.LabelE1, model.LabelE4);
            }

            string tDayStr = string.Empty, dDayStr = string.Empty, tenGodStr = string.Empty;
            EightTextHelper.GetDay(iS.ToString(), model.ddlMonth, model.ddlDay, ref tDayStr, ref dDayStr);
            model.LabelE5 = tDayStr;
            model.LabelE6 = dDayStr;
            model.LabelE8 = EightTextHelper.GetTimeD(iS.ToString(), model.ddlMonth, model.ddlDay, model.ddlHour, model.ddlMinute);
            model.LabelE7 = EightTextHelper.GetTimeT(model.LabelE5, model.LabelE8);

            #endregion

            #region Get TenDays&FuFirst&Plate
            model.typeMode = "H";
            GMDKHelper.GetTenDaysFuFirst(ref model);
            GMDKHelper.GetDPlate(ref model);
            GMDKHelper.GetTPlate(ref model);
            #endregion

            #region Get EightDoor&NineStar&EightGo
            
            GMDKHelper.GetEightDoor(ref model);
            GMDKHelper.GetNineStar(ref model);
            GMDKHelper.GetEightGod(ref model);

            #endregion

            #region Get Good God & Bad God

            GetGMDKGoodGod(ref model);
            GetGMDKBadGod(ref model);

            #endregion

            #region Get Position
            if (!string.IsNullOrEmpty(model.ddlAsk))
            {
                if (model.ddlAsk == "3" || model.ddlAsk == "4" || model.ddlAsk == "5" || model.ddlAsk == "7" || model.ddlAsk == "9")
                    GMDKHelper.GetPosition2(ref model);
                else if (model.ddlAsk == "6")
                    GMDKHelper.GetPosition3(ref model);
                else if (model.ddlAsk == "8")
                    GMDKHelper.GetPosition4(ref model);
                else if (model.ddlAsk == "10")
                    GMDKHelper.GetPosition5(ref model);
                else
                    GMDKHelper.GetDefaultGood(ref model);
            }
            else
                GMDKHelper.GetDefaultGood(ref model);

            GMDKHelper.GetAskRemark(ref model);
            #endregion

            model.CustData = "國曆 " + model.ddlYear + "/" + model.ddlMonth + "/" + model.ddlDay + "/" + " " + model.LabelE8 + "時";
            ViewBag.message1 = @"<script type='text/javascript' language='javascript'>$('#divPanel1').hide();$('#divPanel2').show();</script>";

            if (model.mode != "1")
                ViewBag.message2 = @"<script type='text/javascript' language='javascript'>RunAsk();</script>";
            else
                ViewBag.message2 = "";

            return Index(model);
        }

        #endregion

        #region Private function

        #region Get DropDownList

        /// <summary>
        /// 取得性別下拉資料
        /// </summary>
        private void GetSexList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            SelectListItem si = new SelectListItem();
            si.Text = "男";
            si.Value = "1";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "女";
            si.Value = "2";
            liList.Add(si);
            ViewBag.ddlSex = liList;
        }

        /// <summary>
        /// 取得年下拉資料
        /// </summary>
        private void GetYearList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            int nowYear = DateTime.Now.Year;

            for (int i = nowYear; i <= nowYear && i > 1900; i--)
            {
                if (i == 0)
                    break;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = i.ToString();
                liList.Add(li);
            }

            ViewBag.ddlYear = liList;
        }

        /// <summary>
        /// 取得月下拉資料
        /// </summary>
        private void GetMonthList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 1; i <= 12; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlMonth = liList;
        }

        /// <summary>
        /// 取得日下拉資料
        /// </summary>
        /// <param name="year"></param>
        /// <param name="month"></param>
        private void GetDayList(string year = null, string month = null)
        {
            List<SelectListItem> liList = GetDaySelectListItem(year, month);
            ViewBag.ddlDay = liList;
        }

        /// <summary>
        /// 取得日下拉資料(依月份判斷有幾日, ex:28日,30日,31日)
        /// </summary>
        /// <param name="year">出生年</param>
        /// <param name="month">出生月</param>
        /// <returns></returns>
        public List<SelectListItem> GetDaySelectListItem(string year = null, string month = null)
        {
            int iYear = 0, iRunNum = 0;
            bool bRunMonth = false;

            if (!string.IsNullOrEmpty(year))
            {
                iYear = int.Parse(year);

                if (iYear % 4 == 0)
                    bRunMonth = true;
            }

            if (month == "4" || month == "6" || month == "9" || month == "11")
            {
                iRunNum = 30;
            }
            else if (month == "2")
            {
                if (bRunMonth)
                    iRunNum = 29;
                else
                    iRunNum = 28;
            }
            else
            {
                iRunNum = 31;
            }

            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 1; i <= iRunNum; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            return liList;
        }

        /// <summary>
        /// 取得時下拉資料
        /// </summary>
        private void GetHourList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 0; i <= 23; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlHour = liList;
        }

        /// <summary>
        /// 取得分下拉資料
        /// </summary>
        private void GetMinuteList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();

            for (int i = 0; i <= 59; i++)
            {
                string iStr = i.ToString();
                if (iStr.Length == 1)
                    iStr = "0" + iStr;

                SelectListItem li = new SelectListItem();
                li.Text = li.Value = iStr.ToString();
                liList.Add(li);
            }
            ViewBag.ddlMinute = liList;
        }

        /// <summary>
        /// 取得陰陽下拉資料
        /// </summary>
        private void GetYinYangList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            SelectListItem si = new SelectListItem();
            si.Text = "陽";
            si.Value = "1";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "陰";
            si.Value = "2";
            liList.Add(si);
            ViewBag.ddlYinYang = liList;
        }

        /// <summary>
        /// 取得局數下拉資料
        /// </summary>
        private void GetBureauNumberList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            for (int i = 1; i <= 9; i++)
            {
                string numStr = string.Empty;
                SelectListItem si = new SelectListItem();
                si.Value = i.ToString();

                if (i == 1)
                    si.Text = "一";
                else if (i == 2)
                    si.Text = "二";
                else if (i == 3)
                    si.Text = "三";
                else if (i == 4)
                    si.Text = "四";
                else if (i == 5)
                    si.Text = "五";
                else if (i == 6)
                    si.Text = "六";
                else if (i == 7)
                    si.Text = "七";
                else if (i == 8)
                    si.Text = "八";
                else if (i == 9)
                    si.Text = "九";

                liList.Add(si);
            }


            ViewBag.ddlBureauNumber = liList;
        }

        /// <summary>
        /// 取得年月日時盤下拉資料
        /// </summary>
        private void GetPlateList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            SelectListItem si = new SelectListItem();
            si.Text = "時盤";
            si.Value = "H";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "日盤";
            si.Value = "D";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "月盤";
            si.Value = "M";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "年盤";
            si.Value = "Y";
            liList.Add(si);
            ViewBag.ddlPlate = liList;
        }

        /// <summary>
        /// 取得所求下拉資料
        /// </summary>
        private void GetAskList()
        {
            List<SelectListItem> liList = new List<SelectListItem>();
            SelectListItem si = new SelectListItem();
            si.Text = "求財";
            si.Value = "1";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "求醫";
            si.Value = "2";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "求神";
            si.Value = "3";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "考試";
            si.Value = "4";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "廣告";
            si.Value = "5";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "隱密";
            si.Value = "6";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "約會";
            si.Value = "7";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "博戲";
            si.Value = "8";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "搬家";
            si.Value = "9";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "談判";
            si.Value = "10";
            liList.Add(si);
            si = new SelectListItem();
            si.Text = "競賽";
            si.Value = "11";
            liList.Add(si);
            ViewBag.ddlAsk = liList;
        }

        #endregion

        #region Get Good God & Bad God

        /// <summary>
        /// 奇門遁甲吉神
        /// </summary>
        /// <param name="model"></param>
        private void GetGMDKGoodGod(ref EightTextClass model)
        {
            GMDKHelper.GetSanQiDeShi(ref model); //三奇得使
            GMDKHelper.GetSanQiShengDian(ref model); //三奇升殿
            GMDKHelper.GetSanQiWangXiang(ref model); //三奇旺相格
            GMDKHelper.GetTianFuShi(ref model); //天輔時(天赦時)
            GMDKHelper.GetYuNuShouMenShi(ref model); //玉女守門時
            GMDKHelper.GetTianDun(ref model); //天遁
            GMDKHelper.GetDiDun(ref model); //地遁
            GMDKHelper.GetRenDun(ref model); //人遁
            GMDKHelper.GetShenDun(ref model); //神遁
            GMDKHelper.GetGuiDun(ref model); //鬼遁
            GMDKHelper.GetFengDun(ref model); //風遁
            GMDKHelper.GetYunDun(ref model); //雲遁
            GMDKHelper.GetLongDun(ref model); //龍遁
            GMDKHelper.GetHuDun(ref model); //虎遁
            GMDKHelper.GetSanZha(ref model); //三詐
            GMDKHelper.GetDiJia(ref model); //地假
            GMDKHelper.GetTianJia(ref model); //天假
            GMDKHelper.GetRenJia(ref model); //人假
            GMDKHelper.GetShenJia(ref model); //神假
            GMDKHelper.GetGuiJia(ref model); //鬼假
            GMDKHelper.GetFeiNiaoDieXue(ref model); //飛鳥跌穴
            GMDKHelper.GetQingLongFanShou(ref model); //青龍返首
            GMDKHelper.GetYuNuShouMenFang(ref model); //玉女守門方
            GMDKHelper.GetQuanYi(ref model); //權怡
            GMDKHelper.GetXiangZuo(ref model); //相佐
            GMDKHelper.GetDiSiMen(ref model); //地私門
        }

        /// <summary>
        /// 奇門遁甲兇神
        /// </summary>
        /// <param name="model"></param>
        private void GetGMDKBadGod(ref EightTextClass model)
        {
            GMDKHelper.GetQingLongTaoZou(ref model); //青龍逃走
            GMDKHelper.GetBaiHuChangKuang(ref model); //白虎猖狂
            GMDKHelper.GetZhuQueRuJiang(ref model); //朱雀入江
            GMDKHelper.GetTengSheYaoJiao(ref model); //騰蛇妖嬌
            GMDKHelper.GetDaGe(ref model); //大格
            GMDKHelper.GetXiaoGe(ref model); //小格(伏格)
            GMDKHelper.GetXingGe(ref model); //刑格
            GMDKHelper.GetYearGe(ref model); //歲格
            GMDKHelper.GetMonthGe(ref model); //月朔格
            GMDKHelper.GetDayGe(ref model); //日格
            GMDKHelper.GetTimeGe(ref model); //時格(伏吟格)
            GMDKHelper.GetBo(ref model); //勃
            GMDKHelper.GetGe(ref model); //格
            GMDKHelper.GetYingRuBai(ref model); //熒入白
            GMDKHelper.GetBaiRuYing(ref model); //白入熒
            GMDKHelper.GetFuGanGe(ref model); //伏干格
            GMDKHelper.GetFeiGanGe(ref model); //飛干格
            GMDKHelper.GetFuGongGe(ref model); //伏宮格
            GMDKHelper.GetFeiGongGe(ref model); //飛宮格
            GMDKHelper.GetZhanGe(ref model); //戰格(同宮格)
            GMDKHelper.GetEightDoorFuYin(ref model); //八門伏吟
            GMDKHelper.GetNineStarFuYin(ref model); //九星伏吟
            GMDKHelper.GetSixYiFuYin(ref model); //六儀伏吟
            GMDKHelper.GetTenTanGaNFuYin(ref model); //十天干伏吟
        }

        #endregion

        #endregion
    }
}